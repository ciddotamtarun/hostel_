# MySQL + XAMPP setup (HostelPro)

The backend uses **Prisma** with **MySQL**. XAMPP ships MySQL (MariaDB-compatible) on port **3306**.

## 1) Start MySQL in XAMPP

Open the XAMPP Control Panel and start **MySQL** (Apache is only needed if you serve the frontend through XAMPP).

## 2) Create the database

1. Open **phpMyAdmin**: [http://localhost/phpmyadmin](http:/1/localhost/phpmyadmin)
2. Click **New** and create a database named `hostelpro`
3. Collation: **utf8mb4_unicode_ci** (or leave default utf8mb4)

## 3) Configure `backend/.env`

Copy `backend/.env.example` to `backend/.env` and set `DATABASE_URL`.

**Default XAMPP (root, empty password):**

```env
DATABASE_URL="mysql://root:@localhost:3306/hostelpro"
```

If your root user has a password:

```env
DATABASE_URL="mysql://root:YOUR_PASSWORD@localhost:3306/hostelpro"
```

**Dedicated user (recommended):** create a user in phpMyAdmin with full rights on `hostelpro`, then:

```env
DATABASE_URL="mysql://hosteluser:hostelpass123@localhost:3306/hostelpro"
```

## 4) Create tables and optional demo data

```bash
cd backend
npm install
npx prisma generate
npx prisma db push
npm run db:seed
```

- `db push` applies the schema in `prisma/schema.prisma` to your MySQL database.
- `db:seed` inserts sample hostel, users, rooms, students, etc.

Default seeded admin (see console output after seed):

- Email: `admin@srisaihostel.com`
- Password: `admin123`

## 5) Run the API

```bash
npm run dev
```

Check: [http://localhost:5000/health](http://localhost:5000/health)

## 6) Point the frontend at the API

In the browser console (or before loading pages), set the API base if needed:

```js
localStorage.setItem("HOSTELPRO_API_BASE", "http://localhost:5000/api/v1");
```

## If `npx prisma generate` fails with `EPERM` / `rename ... query_engine-windows.dll.node`

Something is locking files under `backend/node_modules/.prisma` (often **nodemon** still running, **OneDrive** syncing the folder, or antivirus). Do this:

1. Stop **all** terminals running `npm run dev` / nodemon for this project.
2. Optionally pause OneDrive sync for the `hostelpro` folder or move the project outside `OneDrive`.
3. Run again: `cd backend` → `npx prisma generate`
4. Start the server: `npm run dev`

## Manual SQL (optional)

To inspect or run DDL yourself, see:

- `backend/prisma/init_schema.sql`

## Docker alternative

If you prefer Docker MySQL instead of XAMPP, use:

```bash
docker-compose up -d mysql redis
```

Then set `DATABASE_URL` to match `docker-compose.yml` (user `hosteluser`, password `hostelpass123`, database `hostelpro`).
