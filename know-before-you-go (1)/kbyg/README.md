# Know Before You Go (KBYG)

A professional travel information platform covering 10 African destinations. Travellers get everything they need before landing — visa requirements, cultural dos and don'ts, health advisories, and emergency contacts, all in one place.

---

## Stack

| Layer    | Technology                      |
|----------|---------------------------------|
| Frontend | HTML · CSS · Vanilla JS         |
| Backend  | Node.js · Express               |
| Database | PostgreSQL via Supabase          |
| Auth     | JWT (admin routes only)         |
| Cache    | Redis (optional, rate limiting) |

---

## Project Structure

```
know-before-you-go/
├── frontend/
│   ├── user/               Public-facing app
│   │   ├── index.html      Country grid + detail view
│   │   ├── css/main.css    All styles
│   │   ├── js/config.js    API base URL + endpoints
│   │   ├── js/api.js       HTTP fetch wrapper
│   │   └── js/app.js       Full application logic
│   └── admin/
│       ├── index.html      Admin dashboard
│       ├── css/admin.css   Admin styles
│       └── js/admin.js     Dashboard logic
├── backend/
│   ├── server.js           Express entry point
│   ├── package.json
│   ├── .env.example
│   ├── config/db.js        Supabase client
│   ├── middleware/auth.js  JWT verification
│   └── routes/
│       ├── countries.js    GET /api/v1/countries
│       ├── visa.js         GET /api/v1/visa/:code
│       ├── health.js       GET /api/v1/health/:code
│       ├── dosDonts.js     GET /api/v1/dosDonts/:code
│       ├── general.js      GET /api/v1/general/:code
│       ├── emergency.js    GET /api/v1/emergency/:code
│       ├── newsletter.js   POST /api/v1/newsletter
│       ├── auth.js         POST /api/v1/auth/*
│       ├── users.js        GET /api/v1/users (admin)
│       ├── feedback.js     POST /api/v1/feedback
│       └── admin.js        GET /api/v1/admin/*
├── database/
│   ├── migrations/
│   │   ├── 001_create_tables.sql
│   │   └── 002_add_feedback.sql
│   └── seeds/
│       └── seed_data.sql
├── docs/                   Architecture diagrams + ERD (Jonathan)
├── .gitignore
└── README.md
```

---

## Quick Start

### 1. Clone and install

```bash
git clone https://github.com/your-org/know-before-you-go.git
cd know-before-you-go/backend
npm install
```

### 2. Configure environment

```bash
cp .env.example .env
# Fill in your Supabase URL, anon key, service key, and JWT secret
```

### 3. Run migrations

In your Supabase SQL editor, run in order:
1. `database/migrations/001_create_tables.sql`
2. `database/migrations/002_add_feedback.sql`
3. `database/seeds/seed_data.sql`

### 4. Start the backend

```bash
npm run dev    # development with nodemon
npm start      # production
```

### 5. Open the frontend

Point a static server at `frontend/user/` or open `index.html` directly.

Update the `API_BASE` constant in `frontend/user/js/config.js` to match your backend URL.

---

## API Reference

| Method | Endpoint                    | Auth     | Description              |
|--------|-----------------------------|----------|--------------------------|
| GET    | /api/v1/countries           | Public   | All 10 countries         |
| GET    | /api/v1/countries/:code     | Public   | Single country overview  |
| GET    | /api/v1/visa/:code          | Public   | Visa requirements        |
| GET    | /api/v1/health/:code        | Public   | Health advisories        |
| GET    | /api/v1/emergency/:code     | Public   | Emergency numbers        |
| GET    | /api/v1/dosDonts/:code      | Public   | Cultural guidelines      |
| GET    | /api/v1/general/:code       | Public   | General country info     |
| POST   | /api/v1/newsletter          | Public   | Subscribe to newsletter  |
| POST   | /api/v1/feedback            | Public   | Submit feedback          |
| POST   | /api/v1/auth/register       | Public   | Register admin account   |
| POST   | /api/v1/auth/login          | Public   | Login, returns JWT       |
| GET    | /api/v1/admin/subscribers   | JWT      | List all subscribers     |
| GET    | /api/v1/admin/feedback      | JWT      | List all feedback        |
| GET    | /api/v1/users               | JWT      | List admin users         |

---

## Countries Covered

Rwanda (RW) · Kenya (KE) · Tanzania (TZ) · Uganda (UG) · Nigeria (NG)  
Ghana (GH) · South Africa (ZA) · Morocco (MA) · Ethiopia (ET) · Senegal (SN)

---

## Docs

Architecture diagrams and database ERD are maintained in the `docs/` folder by Jonathan.

---

## Contributing

1. Branch from `main`
2. Follow the existing code style — no emojis, no console logs in production
3. Test all API routes before opening a pull request
4. Never commit `.env` files or credentials
