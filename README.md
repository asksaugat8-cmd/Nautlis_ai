# Nautilus AI

Seafood factory-floor production and traceability MVP built with Next.js, TypeScript, Tailwind CSS, Prisma and SQLite.

## Project source
The complete project source, including application pages, API routes, Prisma schema/migration, seed script, OCR review and detailed setup guide, is included in **[nautilus-ai-project.tar.gz](./nautilus-ai-project.tar.gz)**.

Extract the archive:

```bash
tar -xzf nautilus-ai-project.tar.gz
cd nautilus-ai
npm install
cp .env.example .env
npx prisma generate
npx prisma migrate dev --name init
npm run db:seed
npm run dev
```

Open http://localhost:3000.

## Main screens
- `/` — Supervisor live floor entry
- `/intake` — Vessel and batch intake
- `/rollup` — Daily shift rollup and CSV export

## OCR / roster verification
The provided worker-sheet photos do not support a reliable transcription of every employee name. The seed script uses job slots 1–60 with `VERIFY NAME` placeholders instead of inventing identities. Confirm names before production use. See `docs/OCR-REVIEW.md` inside the archive.

## Deployment note
This is an MVP foundation, not a hardened production deployment. Add supervisor authentication, role-based access, audit history, PostgreSQL hosting, backups and operational validation before factory-wide use.
