# Booking Dashboard

Laravel / PHP work for a booking dashboard: database migrations and dashboard code, with a Docker Compose setup.

> ⚠️ **Honest scope:** as currently pushed, this repository is **incomplete / work in progress**. It does **not** contain a full Laravel application (no `composer.json`, no `app/` tree). What is here is listed below — this README documents exactly that, nothing more.

## What is in this repo

- **Laravel migration files at the root** for: `users`, `admin`, `client`, `category`, `sub_category`, `center`, `city`, `waiter`, and `booked` tables (note: the filenames contain the original `create_*_tabel.php` spelling).
- A `Dashboard/` folder.
- A `docker-compose.yml` for local services.

## Suggested next steps (for the owner)

1. Move the migrations into a standard Laravel structure under `database/migrations/`.
2. Add the rest of the Laravel application (`composer.json`, `app/`, routes, views) or clearly keep this repo as a migrations/dashboard extract.
3. Rename the `*_tabel.php` files to `*_table.php` when regenerating migrations.

## License

MIT — see [LICENSE](LICENSE).
