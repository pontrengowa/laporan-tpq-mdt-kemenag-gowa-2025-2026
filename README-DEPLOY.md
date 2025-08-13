
FULLSTACK Laporan TPQ & MDT - Deployment Guide
=============================================

Contents:
- backend/        (Flask app, Dockerfile)
- frontend/       (simple info page)
- docker-compose.yml

Quick start (local, Docker):
1. Install Docker & Docker Compose.
2. From project root, run:
   docker-compose up --build -d
3. App will be on http://localhost:5000
   - Submit form: http://localhost:5000/
   - Admin: http://localhost:5000/admin?token=changeme  (change ADMIN_TOKEN in docker-compose or env)

Using SQLite (default): works out of the box. For production, use a managed DB (Postgres/MySQL). Set DATABASE_URL env var accordingly.

Files upload: saved to ./backend/uploads and served at /uploads/<filename>.

Change admin token:
- In docker-compose.yml change environment ADMIN_TOKEN to a secure random string, or in deployment platform set ADMIN_TOKEN secret.

Deploy to Render / Railway / DigitalOcean App Platform:
- Push repo to GitHub.
- Create a new service in Render as a Web Service, connect to GitHub repo, choose Docker, and set env var ADMIN_TOKEN.
- Or push to Railway/DO following their docs and set env vars.

Security notes:
- Protect ADMIN_TOKEN. Use HTTPS for public deployment.
- For production, consider adding authentication (username/password), rate-limiting, virus scanning for uploads, and S3 for file storage.

Need help deploying? I can deploy this to Render (free tier) for you and provide the public URL if you give me permission to access your GitHub or want me to guide step-by-step.
