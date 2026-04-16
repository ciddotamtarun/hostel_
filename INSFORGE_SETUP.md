# HostelPro on InsForge

This project is now prepared for InsForge deployment with Prisma migrations and database bootstrap scripts.

## 1) Backend environment

1. Copy `backend/.env.insforge.example` to `backend/.env`.
2. Set `DATABASE_URL` to your InsForge **MySQL** connection string (format: `mysql://USER:PASSWORD@HOST:3306/DB_NAME`).
3. Set secure `JWT_SECRET` and `JWT_REFRESH_SECRET`.
4. Keep `SEED_DATABASE=false` for production. Set `true` only if you need demo data.

## 2) Install backend dependencies

```bash
cd backend
npm install
```

## 3) Create tables in InsForge DB

Two options are supported:

- **Recommended (migration aware):**

```bash
npm run db:init
```

- **Fallback (schema push):**

```bash
npm run db:init:push
```

The setup command below also works and auto-falls back to `db push` if needed:

```bash
npm run setup:insforge
```

## 4) Optional SQL artifact

- Generated SQL from Prisma schema: `backend/prisma/init_schema.sql`
- Prisma migration file: `backend/prisma/migrations/0001_init/migration.sql`

You can run this SQL manually in InsForge SQL editor if your workflow requires manual execution.

## 5) Start backend

```bash
npm start
```

Health endpoint:

- `GET /health`

## 6) Frontend API connection

Frontend requests are configured through `frontend/js/api.js`. Ensure the base URL points to your deployed backend domain on InsForge.
