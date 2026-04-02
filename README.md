# Next JS & Postgress App

A Next.js web application that uses PostgreSQL for persistence, with Prisma for schema and migrations. It provides a full-stack setup for local development and optional Docker-based runs.

## Run locally

Prerequisites: Node.js, PostgreSQL, and (for PDF processing on macOS) Ghostscript and GraphicsMagick — `brew install gs graphicsmagick`.

From the project root:

```bash
npm install

cp .env.example .env
# Set DATABASE_URL and other values in .env

npx prisma generate && npx prisma migrate dev

npm run dev
```

Open `http://localhost:7331`.

Production build:

```bash
npm run build
npm run start
```

## Run with Docker

From the project directory:

```bash
docker compose up
```

Adjust services and environment variables in `docker-compose.yml` and `.env` as needed for your machine.
