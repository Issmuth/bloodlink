# BloodLink

A platform that connects health centers with nearby blood donors. Health centers post blood requests, donors see the ones they can answer, and a Telegram bot helps get the word out.

This repo holds both halves of the app:

- **`bloodlink-backend/`:** the REST API
- **`bloodlink-frontend/`:** the web app for donors and health centers

## Backend

Express and Prisma (SQLite in development), with JWT sign-in, bcrypt password hashing and rate limiting.

Routes cover auth, donors, health centers, blood requests, users and the Telegram bot webhook.

```bash
cd bloodlink-backend
npm install
cp env.example .env      # then fill in your own values
npx prisma migrate dev
npm run dev              # http://localhost:5000
```

## Frontend

Next.js and Tailwind CSS, with sign-up and sign-in, a dashboard for donors and one for health centers, blood request pages and a dark mode.

```bash
cd bloodlink-frontend
npm install
npm run dev              # http://localhost:3000
```

The frontend calls the API at `http://localhost:5000/api` unless you set `NEXT_PUBLIC_API_URL`.

## Team

Built with [samuelAemro12](https://github.com/samuelAemro12).
