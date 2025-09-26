# Backend Deployment Guide

For PaaS platforms like Render, Railway, or Fly.io:

## Build Command
```bash
pip install -r requirements-deploy.txt
```

## Start Command
```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

## Environment Variables
Ensure these environment variables are set in your deployment platform:

- `DATABASE_URL`: PostgreSQL connection string (from Neon or similar)
- `JWT_SECRET`: Strong secret for token signing
- `APP_AES_KEY`: Base64-encoded AES key for data encryption
- `APP_ENV`: Set to "production"

## Additional Steps
1. Run database migrations on first deploy using `alembic upgrade head`
2. Configure CORS origins to your frontend domains
