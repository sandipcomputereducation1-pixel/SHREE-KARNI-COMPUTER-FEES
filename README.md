# Shree Karni Computer – Fee Management

This version supports PostgreSQL (Supabase) on Render Free. If `DATABASE_URL` is present, the app uses PostgreSQL. Without it, local development uses SQLite.

## Render environment variables
- `DATABASE_URL`: Supabase **Session pooler** PostgreSQL URI (keep secret; do not commit it).
- `SECRET_KEY`: long random secret.
- `ADMIN_USERNAME`: existing admin username.
- `ADMIN_PASSWORD`: used only to create a first admin if the database has no admin record.

## Deploy and restore old records
1. Keep the downloaded SQLite backup file safe.
2. Add `DATABASE_URL` to Render Environment.
3. Upload this updated project to the GitHub repository connected to Render.
4. Deploy and wait for the service to become Live.
5. Log in using the old admin credentials if the old backup has been imported; before import, the app creates an admin from `ADMIN_USERNAME` / `ADMIN_PASSWORD`.
6. Open `/restore-backup`, select `shree_karni_fees_backup.db`, and submit once.
7. Confirm dashboard totals and Students / Reports pages. Download a fresh backup from `/backup`.

The restore route refuses to import if student or payment rows already exist, preventing accidental duplicate imports. Keep a separate copy of the original `.db` file.

## Features
- Admin login; student registration, search, edit and archive
- Courses and fee setup; Cash, UPI and Bank payments
- Installment tracking, receipts, dashboard, date-wise reports and CSV export
- Downloadable SQLite-format backup generated from the active database
