# GEU Academic Connect - Improved Full Project

This improved project includes:
- Backend: Node.js + Express + PostgreSQL with optional S3 upload support.
- Frontend: React + Vite + Tailwind UI that matches provided screenshots (student/teacher/admin dashboards).
- DB: `db/schema_postgres.sql` (same as before) and a Windows PowerShell script to run migrations.
- Scripts to bootstrap DB on Windows.

## Quick start (Windows)

1. Install PostgreSQL, Node.js (LTS), and Git.
2. Unzip project and open PowerShell in project root.

3. Edit `backend/.env` (copy from `.env.example`) and set values:
   - `DATABASE_URL` e.g. postgres://geu_user:geu_pass@localhost:5432/geu_connect
   - `JWT_SECRET`
   - To use S3, set `USE_S3=true` and provide AWS_BUCKET, AWS_REGION, AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY. Otherwise files are stored locally in backend/uploads.

4. Run the DB migration script (PowerShell):
   ```
   cd project_root
   .\migrations\run_migrations.ps1
   ```
   This runs `psql` to execute `db/schema_postgres.sql`. Make sure `psql` is in PATH.

5. Install backend:
   ```
   cd backend
   npm install
   npm run start
   ```

6. Install frontend:
   ```
   cd frontend
   npm install
   npm run dev
   ```
   Vite frontend will start on port 5173 by default.

7. Open browser to the frontend and use the app.

See the `README` and code comments for more details.

