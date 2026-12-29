![[Pasted image 20261008200838.png]]


Open two terminals in VS Code (**Terminal → New Terminal**, then the **+** button for the second one). Use one for the backend and one for the frontend.

#### 1. Start the database (once per restart)

PostgreSQL has to be running first:

LC_ALL=en_US.UTF-8 pg_ctl -D /opt/homebrew/var/postgresql@15 start

If it says "another server might be running", Postgres is already up and you can carry on.

#### 2. Backend (terminal 1)

cd "/Users/sumitkumar/Desktop/Claude Finvault/FinVault-/backend"

DECISION_PROVIDER=stub LLM_PROVIDER=stub CORS_ORIGINS="http://localhost:5173,http://127.0.0.1:5173" .venv/bin/uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload

- The API runs at [http://localhost:8000](http://localhost:8000), with the interactive API docs at [http://localhost:8000/docs](http://localhost:8000/docs).
- `--reload` restarts the server whenever you save a Python file.
- The `stub` settings let the AI parts (Jev and the assistant) run without any API keys.

#### 3. Frontend (terminal 2)

cd "/Users/sumitkumar/Desktop/Claude Finvault/FinVault-/frontend"

npm run dev

Open [http://localhost:5173](http://localhost:5173) in your browser. Sign in with the demo account `user0045@finvault.seed`; its password is the `SEED_PASSWORD` value in backend/scripts/seed_demo_data.py.

#### To stop

Press **Ctrl + C** in each terminal. To also shut down the database:

pg_ctl -D /opt/homebrew/var/postgresql@15 stop

**If something fails:**

- If the frontend says `vite: command not found`, run `npm install` in the `frontend` folder first.
- If the backend complains about missing packages, run `.venv/bin/pip install -r requirements.txt` in the `backend` folder.



Azure Data Engineer | 4 Yrs | ADF, Azure Databricks, PySpark, Spark SQL, Delta Lake, Unity Catalog, Synapse | Lakehouse & Medallion Architecture | Star Schema, SCD2 | SQL, Python | AWS Glue