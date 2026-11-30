# MediMate AI — Personal Health Copilot

MediMate uses a React + Vite frontend, a Python Flask API, and MySQL for accounts and private health records. Netlify hosts the frontend and forwards `/api/*` requests through its function proxy to Flask. Flask—not the browser or Netlify—connects to MySQL.

## Existing backend and data model

The Flask application entry point is `medimate_ai.run:app`; its factory is `medimate_ai.app:create_app`. The existing SQLAlchemy models and `medimate_ai/schema.sql` cover users, profiles, private medical documents and extracted results, observations, medication records, summaries, timelines, chat sessions/messages, preferences, and audit logs. The app retains these normalized tables rather than creating duplicate report/chat schemas. Existing protected read/write APIs are scoped to `current_user`.

Flask registration and login use the existing password hash in `users.password_hash` and Flask's signed, HTTP-only session/remember cookies. The old browser-only email gate is not authentication and no longer grants access to protected records. There is no email verification step. Registration and persistent APIs require a configured, reachable database.

`/api/health` checks the database connection when one is configured. Development may start with no `DATABASE_URL`; health then reports the database as disabled, and database-backed routes return 503. The unauthenticated `/api/documents/analyze` preview can still extract and summarize a file without database persistence. Production refuses to start without a valid MySQL `DATABASE_URL` and a sufficiently long `SECRET_KEY`. The backend does not create or modify tables on each restart.

## Local setup (Windows PowerShell)

Prerequisites: Python 3.10+, Node.js, a running MySQL server, and (for image OCR) the Tesseract executable. A text-based PDF can be processed with the Python PDF library; a scanned PDF may not contain extractable text.

1. From the repository root, create your local environment file and install backend dependencies:

   ```powershell
   Copy-Item .env.example .env
   python -m pip install -r medimate_ai\requirements.txt
   ```

   `.env` is excluded by `.gitignore`. Generate a secret locally with:

   ```powershell
   python -c "import secrets; print(secrets.token_hex(32))"
   ```

   Put the generated value in `.env` as `SECRET_KEY=...`. Set `DATABASE_URL` to your real MySQL SQLAlchemy URL, in this format:

   ```text
   mysql+pymysql://MYSQL_USER:URL_ENCODED_PASSWORD@MYSQL_HOST:3306/DATABASE_NAME?charset=utf8mb4
   ```

   URL-encode reserved characters in the password. Do not paste credentials into source files, frontend `VITE_*` variables, or this README.

2. Create a database on your MySQL server (if you do not already have one), for example:

   ```sql
   CREATE DATABASE medimate_ai_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   ```

   Then apply `medimate_ai\schema.sql` to that database using MySQL Workbench or your MySQL command-line client. Do not rerun schema changes blindly against an existing database. This repository currently uses checked-in SQL schema/migration files, not an initialized Alembic migration history. The dated Telugu-summary migration is a one-time legacy upgrade for older schemas; inspect existing columns before applying it so it is not run twice. `20261014_add_supabase_user_id.sql` is a historical migration for the retired Supabase login and is not needed for the current Flask password login. If that column already exists, it is left unused; do not drop it as part of this change.

3. Set `GEMINI_API_KEY` in `.env` if you want AI summaries/chat. It is backend-only. For a local database-free start, leave `DATABASE_URL` empty; account, profile, record, and chat APIs will not work in that mode.

4. Start Flask from the repository root:

   ```powershell
   python -m medimate_ai.run
   ```

   The default address is `http://127.0.0.1:5000`. Verify the service and database state:

   ```powershell
   Invoke-RestMethod http://127.0.0.1:5000/api/health
   ```

   `"database": "ready"` confirms Flask can connect and the modeled tables exist. `"database": "disabled"` means persistent features are not available; it is not a successful database connection. A schema mismatch returns HTTP 503 with the missing table names.

5. In a second PowerShell terminal, install and run the frontend:

   ```powershell
   npm install
   npm run dev
   ```

   Vite proxies `/api` to `http://127.0.0.1:5000` by default. If Flask is listening elsewhere, set `FLASK_BACKEND_URL` in `.env` and restart Vite. Keep `VITE_API_BASE_URL=/api` so browser requests stay same-origin and session cookies pass through the proxy.

6. Run the checks:

   ```powershell
   npm run lint
   npm run build
   python -m pytest medimate_ai\tests -v
   ```

   The backend test suite uses its configured test database (SQLite by default). Passing those tests does not verify production MySQL connectivity.

## Deployment

### Flask and MySQL

1. Deploy the Flask service to a Python host and provision a managed MySQL database. Apply `medimate_ai/schema.sql` to a new database, or carefully apply the appropriate one-time SQL upgrade(s) to an existing database.
2. Use the repository root for the service:
   - Build/install: `pip install -r medimate_ai/requirements.txt`
   - Start: `gunicorn medimate_ai.run:app --bind 0.0.0.0:$PORT`
3. Configure backend environment variables on the Python host:
   - `FLASK_ENV=production`
   - `SECRET_KEY`: a randomly generated value of at least 32 characters
   - `DATABASE_URL`: a real `mysql+pymysql://...` URL with URL-encoded reserved password characters
   - `GEMINI_API_KEY`: backend-only, required for AI processing
   - `UPLOAD_FOLDER`: private persistent storage for uploaded medical files
4. Configure persistent, access-restricted file storage and database backups. The local upload directory is not appropriate for a production host with ephemeral storage.
5. Check the deployed service's `/api/health`. `"database": "ready"` means the Flask process successfully executed a database connectivity check. No live MySQL connection is claimed by this repository setup until that check succeeds against your configured server.

### Netlify

1. Build the existing frontend with `npm run build` and publish `dist`.
2. Set `BACKEND_URL` in Netlify to the Flask service origin only, without `/api` or a route path. Set `VITE_API_BASE_URL=/api` as a build environment variable, then redeploy.
3. The Netlify function forwards `/api/*` requests and session cookies to Flask. It now returns an explicit 503 if `BACKEND_URL` is missing rather than silently switching to its duplicate direct-MySQL implementation. The browser therefore talks same-origin to Netlify; Flask CORS does not need to permit arbitrary site origins.
4. Never place `DATABASE_URL`, `SECRET_KEY`, or `GEMINI_API_KEY` in a `VITE_*` variable. Keep all of them exclusively in the backend environment.

## API and privacy notes

- `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`, and `POST /api/auth/logout` implement MySQL-backed account sessions.
- Protected medical routes require the Flask session cookie and return only the signed-in user's records.
- `POST /api/documents/upload` stores the report and analysis in MySQL and private filesystem storage; it requires login, a working database, and Gemini configuration.
- `POST /api/documents/analyze` is a non-persistent preview route and does not create a user record. It requires Gemini for the summary. It is only unauthenticated in database-free development; when the database is enabled, it requires a Flask session.
- Live ABHA/ABDM identity verification is not configured. FHIR-format export is not an ABDM connection or certification.
- OCR and AI output must be checked against the original report and reviewed by a clinician. MediMate is not a diagnostic or emergency-care service. No regulatory compliance is claimed.
