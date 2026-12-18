# DocMind RAG — local setup

Source snapshot: d398181. This package contains source code, not a running service or a copy of the hosted database. Use a fresh Supabase Auth project and your own AI credentials. No account, token, production URL or private configuration is required from the sender.

## 1. Prerequisites and configuration

Install Docker with Compose, Python 3.11, and Node.js 22 with npm. Extract the whole ZIP. Run the following from the folder containing this guide.

- Copy the root .env.example to .env. Keep the local DATABASE_URL for the included PostgreSQL + pgvector service. Set SUPABASE_URL and SUPABASE_ANON_KEY from your own Supabase project. Enable email/password authentication and configure the local site URL http://localhost:5173 for sign-in.
- For the default OpenAI configuration, supply OPENAI_API_KEY. Alternatively set LLM_PROVIDER=groq, EMBEDDING_PROVIDER=gemini, EMBEDDING_DIMENSIONS=768 and supply GROQ_API_KEY and GEMINI_API_KEY with model names available to your accounts. Choose the embedding model and dimensions before first startup. Provider calls may cost money.
- Optional Redis: set REDIS_URL=redis://127.0.0.1:6379/0 in the root .env for shared rate limits and query-vector caching. Otherwise leave it blank.
- Copy frontend/.env.example to frontend/.env.local. Set the same Supabase URL and public anon key. Never put database passwords, service-role keys or AI keys in the frontend. Leave VITE_API_BASE_URL blank for the local Vite proxy.

## 2. Start services

From the project root:

    docker compose up -d db redis

Wait for the database to be healthy (docker compose ps). The API creates tables and indexes on first startup.

## 3. Backend — first terminal

Windows PowerShell:

    cd backend
    py -3.11 -m venv .venv
    .\.venv\Scripts\python.exe -m pip install -r requirements.txt
    .\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000

macOS/Linux:

    cd backend
    python3.11 -m venv .venv
    .venv/bin/python -m pip install -r requirements.txt
    .venv/bin/python -m uvicorn app.main:app --host 127.0.0.1 --port 8000

Check http://127.0.0.1:8000/api/health and http://127.0.0.1:8000/docs.

## 4. Frontend — second terminal, starting from project root

    cd frontend
    npm ci
    npm run dev

Open http://localhost:5173, create an account, confirm the email if required and sign in. Upload only docs/testing/fixtures/RAG_Test_Document.docx. Try “Who manages Silver Fern?” The expected answer is Isha Rao. The test report contains answers and is not a document to upload.

The Postman environment in this ZIP targets the local API. Supply a short-lived test user access token locally if you use it. See README.md for architecture, tests, limits and optional verification. Stop the servers with Ctrl+C and run docker compose down from the project root. Do not redistribute your populated environment files.