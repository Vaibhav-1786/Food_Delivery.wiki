## Prerequisites

- Python 3.10+
- Node.js 18+ and npm
- MySQL 8+
- Optional: Razorpay account, OpenRouter key, Google OAuth Client ID and an SMS provider

## 1. Backend

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
# Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
```

Configure the database and required secrets in `.env`.

## 2. Database

```bash
mysql -h <host> -u <user> -p < ../database/schema.sql
```

Apply the migration files in numeric order:

```bash
for f in ../database/migrations/*.sql; do
  mysql -h <host> -u <user> -p food_delivery < "$f"
done
```

Then load reference seed data:

```bash
mysql -h <host> -u <user> -p food_delivery < ../database/seed.sql
```

The repository also provides `backend.utils.seed_runner` for application-level seed data.

## 3. Start API

```bash
cd backend
python -m backend.app
```

Default API: `http://localhost:5000/api`

Health endpoint: `http://localhost:5000/api/health`

## 4. Frontend

```bash
cd frontend
npm install
cp .env.example .env
npm run dev
```

Default frontend: `http://localhost:5173`

## Production build

```bash
npm run build
```

The Vite build is generated in `frontend/dist`.
