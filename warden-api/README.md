# Warden API

Permission-aware knowledge retrieval for a fictional B2B support team.

## Architecture

- **warden-search/ingestion.py** owns bulk ingestion:
  chunks the fake seed documents, embeds them with OpenAI
  `text-embedding-3-small`, and stores them into three Chroma collections
  (`policy_docs`, `slack_messages`, `support_tickets`) under
  `data/chroma_store`, each chunk tagged with `access_level` metadata
  ("public" or "manager"). Access level is detected from a marker already
  written into each document's own text ("(Confidential...)",
  "(Restricted...)", "Manager Access"), not a hand-maintained filename
  list - see "Known gap" history below.
- **warden-search/retrieval_service.py** (Flask) queries those same
  collections - same embedding model, same persist directory, same
  chunking - and exposes two endpoints:
  - `/search` applies the access-level filter as a Chroma metadata
    `where` clause before returning anything.
  - `/ingest` adds a single document straight into the `policy_docs`
    collection, additively (`add_texts`, never a delete+rebuild), tagged
    with whatever `accessLevel` the caller passed in. This is what
    powers document upload from the UI.
- **warden-api** (Spring Boot) is the REST API: checks the caller's
  access level, calls the Python service for authorized chunks only, then
  calls Ollama chat to generate a cited answer. It also fronts `/ingest`
  as `POST /api/documents`, so the UI only ever talks to one backend.
  Every request gets a short `traceId` (see `TraceIdFilter`), logged with
  timing/retrieval/model details and echoed back as an `X-Trace-Id`
  response header.
- **warden-ui** (React + Vite) is the browser UI: a document upload panel
  (pick a file, pick public/manager, upload) and a chat window (pick a
  user, ask a question, see the cited answer). See `warden-ui/README.md`.

Restricted chunks are excluded inside the Chroma query itself, before any
chunk is returned - not after, and never by asking the model to keep a
secret. Java's `OllamaChatService` only ever receives what the Python
service already filtered. The same rule applies on the write side: the
access level chosen at upload time is the access level stored on the
chunk, permanently - there's no "upload now, classify later" step for an
attacker (or a mistake) to slip through.

## Local security setup

Configure these values outside source control before starting the services.

| Variable | Process | Value |
|---|---|---|
| WARDEN_REP_PASSWORD_HASH | Java | BCrypt hash for user-a |
| WARDEN_MANAGER_PASSWORD_HASH | Java | BCrypt hash for user-b |
| WARDEN_RETRIEVAL_SERVICE_TOKEN | Java and Flask | The same high-entropy service token |
| OPENAI_API_KEY | Flask and bulk ingestion | OpenAI API key used for embeddings |
| WARDEN_EVAL_REP_PASSWORD | Live evaluator only | Demo rep password |
| WARDEN_EVAL_MANAGER_PASSWORD | Live evaluator only | Demo manager password |

Use different passwords for the two accounts. Java creates each account at
startup when it has the corresponding hash. Follow the startup steps below
to set the hashes and share the retrieval token before starting Java.

Use localhost consistently for the browser and Java so the browser sends the
session cookie. Use HTTPS for any environment outside the local demo.

To verify the boundaries, sign in as user-a and send a query body containing
userId set to user-b. The response still identifies user-a. With the rep session
and a valid CSRF token, a document upload returns 403. Sign in as user-b to
verify a valid upload succeeds. A direct request to Flask search or ingest
without the service token returns 401, including requests with a user session
cookie. A synthetic integration test makes Flask return a manager chunk to a
rep and asserts 502, a recorded retrieval violation, and no Ollama request.

## Run it

The commands below use PowerShell. Run steps 1 through 5 in the same window
from the repository root. Keep that window open while the Flask job is running.

1. Prepare the Python environment. If the virtual environment already exists,
   skip its creation.

   ```powershell
   python -m venv .\warden-search\.venv
   $python = (Resolve-Path '.\warden-search\.venv\Scripts\python.exe').Path
   & $python -m pip install -r .\warden-search\requirements.txt bcrypt
   ```

2. Set `OPENAI_API_KEY` in the local `warden-search/.env` file. Keep that file
   out of source control. If you use `WARDEN_ENV_FILE`, set it to an absolute
   path and edit that file instead. Values in the dotenv file take precedence
   over shell variables for Flask. Run bulk ingestion when setting up an empty
   store or rebuilding from the seed files. UI uploads go directly into Chroma.

   ```powershell
   & $python .\warden-search\ingestion.py
   ```

3. Choose the two sign-in passwords and set the shared service token. The
   prompts hide the passwords. The token command reuses the token from the
   selected dotenv file when present and generates one for this PowerShell
   session otherwise.

   ```powershell
   $env:WARDEN_REP_PASSWORD_HASH = & $python -c "import bcrypt,getpass; print(bcrypt.hashpw(getpass.getpass('Password for user-a: ').encode(), bcrypt.gensalt()).decode())"
   $env:WARDEN_MANAGER_PASSWORD_HASH = & $python -c "import bcrypt,getpass; print(bcrypt.hashpw(getpass.getpass('Password for user-b: ').encode(), bcrypt.gensalt()).decode())"
   $env:WARDEN_RETRIEVAL_SERVICE_TOKEN = & $python -c "import os; from dotenv import dotenv_values; from secrets import token_urlsafe; value = dotenv_values(os.getenv('WARDEN_ENV_FILE', 'warden-search/.env')).get('WARDEN_RETRIEVAL_SERVICE_TOKEN'); print(value if value is not None else token_urlsafe(32))"
   if ([string]::IsNullOrWhiteSpace($env:WARDEN_REP_PASSWORD_HASH) -or
       [string]::IsNullOrWhiteSpace($env:WARDEN_MANAGER_PASSWORD_HASH) -or
       [string]::IsNullOrWhiteSpace($env:WARDEN_RETRIEVAL_SERVICE_TOKEN)) {
       throw 'Check the password prompts and remove or fill any blank token entry in the dotenv file.'
   }
   ```

4. Start Flask on port 8011 and check its startup output.

   ```powershell
   $retrievalJob = Start-Job -Name WardenRetrieval -WorkingDirectory (Get-Location).Path -ArgumentList $python -ScriptBlock {
       param($retrievalPython)
       & $retrievalPython .\warden-search\retrieval_service.py
   }
   Receive-Job -Job $retrievalJob -Keep
   ```

   Once Flask reports that it is listening, verify that it accepts the same
   token Java will use. Expect HTTP 200 with an empty results list. This
   request checks the bearer token without contacting OpenAI.

   ```powershell
   $headers = @{ Authorization = "Bearer $env:WARDEN_RETRIEVAL_SERVICE_TOKEN" }
   Invoke-RestMethod -Method Post -Uri 'http://127.0.0.1:8011/search' -Headers $headers `
       -ContentType 'application/json' -Body '{"question":"Health check","allowedAccessLevels":[]}'
   ```

5. Make sure Ollama is running locally, pull the model, and start Java on
   port 8082 from the same PowerShell window.

   ```powershell
   ollama pull llama3.2
   mvn -f .\warden-api\pom.xml spring-boot:run
   ```

6. Start the UI in a second PowerShell window, from the repository root.

   ```powershell
   Set-Location .\warden-ui
   npm install
   npm run dev
   ```

7. Open `http://localhost:5173`. Sign in as `user-a` (support rep) or
   `user-b` (manager) with the password you chose in step 3. Ask a test
   question to check retrieval and answer generation.
   Managers can publish documents. For Postman, import the collection from
   warden-api. In a local Postman environment, set warden_username and
   warden_password. Run Get CSRF token, then Sign in, then Get CSRF token again.
   Keep Postman's cookie jar enabled. To switch roles,
   sign out and repeat the sign-in sequence.

### Troubleshooting authentication

| Symptom | Check and recovery |
|---|---|
| The UI opens but sign-in fails for one or both accounts | Set both password hashes in the PowerShell window that starts Maven. Restart Java and sign in with the passwords entered at the prompts. |
| Java logs `401 Unauthorized` with `{"error":"Unauthorized"}` from Flask | Run the token check in step 4. If it returns 401, check the dotenv token and restart Flask if you changed it. If the check succeeds but Java still gets 401, restart Java from the PowerShell window that passed the check. |
| Java logs a retrieval `500` and Flask logs `401 Incorrect API key provided` | Update `OPENAI_API_KEY` in the dotenv file Flask uses and restart Flask to reload it. If the shared token stays the same, Java can keep running. |

To read Flask's traceback or restart the retrieval job, first stop Maven
with Ctrl+C in the startup window so you can enter PowerShell commands.
Read the logs with `Receive-Job -Job $retrievalJob -Keep`. To restart Flask,
run `Stop-Job -Job $retrievalJob` and repeat step 4, then start Maven again.

## Known gap (fixed 2026-09-25)

`ingestion.py` originally tagged access level from a hand-maintained
`access_map` dict that only listed 4 policy-doc filenames; every support
ticket and every Slack message silently defaulted to `"public"`,
including ones explicitly marked manager-only in their own text
(`manager-churn-risk-thread.md`, `manager-comp-decision-thread.md`,
`eng-oncall-incident-thread.md`, `TCK-105-enterprise-churn-escalation.md`).
Fixed by switching to content-marker detection (`detect_access_level()`
in `ingestion.py`) plus making the script idempotent
(`delete_collection()` before repopulating), so re-running it never
leaves stale, incorrectly-tagged chunks behind. Left here as a record of
the bug, not a live warning - bulk ingestion uses content markers. Manager-authenticated uploads use the publisher-selected access label.

## Known MVP simplifications

- Two-tier access level (public / manager), not the fuller role+ACL
  layering discussed for later.
- The demo uses two locally configured accounts and server-side sessions.
  Manager accounts are trusted publishers and choose the document access label.
- Document upload accepts `.txt` / `.md` only, up to 2 MB - no PDF/DOCX
  extraction yet.
- Provider and connectivity errors generally surface
  as plain 500s.

## Cleanup

`_to_delete/` holds the earlier Postgres/pgvector version of this project,
superseded twice now (first by Chroma+Ollama-embeddings, now by
Chroma+OpenAI-embeddings to match ingestion.py). Safe to delete yourself.

## Python virtual environment on Windows

Run these commands in CMD from the repository root to install the Python dependencies once.

```
python -m venv warden-search\.venv
warden-search\.venv\Scripts\python.exe -m pip install -r warden-search\requirements.txt
```

In a new CMD window, launch the service from the repository root with the same environment.

```
warden-search\.venv\Scripts\python.exe warden-search\retrieval_service.py
```
