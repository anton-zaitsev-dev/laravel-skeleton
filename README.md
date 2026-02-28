# Laravel Skeleton (Docker)

A skeleton for quickly starting Laravel projects with a ready-made Docker setup. Use this repository as a base for new applications.

## Project structure

- **`docker/`** — Docker configuration:
  - `php/Dockerfile` — PHP 8.4 image with required extensions.
  - `nginx/default.conf` — Nginx config (set your own `server_name` when cloning).
- **`docker-compose.yml`** (in project root) — service definitions.
- **`application/`** — Laravel application code:
  - `Makefile` — commands for managing containers and the application.

## Stack

- **PHP 8.4 FPM** (pdo_pgsql, redis, zip, gd, etc.)
- **Nginx** (alpine)
- **PostgreSQL 15**
- **Valkey** (Redis-compatible)
- **Composer & Node.js 22**
- **Laravel 12**
- **Cron** — dedicated container for the scheduler.
- **Worker** — dedicated container for queues.

## Setup

1. **Clone the repository** into your project directory.

2. **Docker environment variables**  
   In the project root, create a `.env` file (e.g. from `.env.example`) and set:
   - `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`
   - optionally `DB_FORWARD_PORT` (default: 54320)

3. **Start containers** (from the `application/` directory):
   ```bash
   cd application && make up
   ```

4. **Install Laravel dependencies** (if the app is not yet installed):
   ```bash
   make install
   ```
   Or manually:
   ```bash
   make bash
   # inside the container:
   composer install && npm install && npm run build
   ```

5. **Configure `application/.env`** for Docker:
   - `DB_HOST=db`, `DB_CONNECTION=pgsql`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` — match your root `.env`
   - `REDIS_HOST=valkey`
   - `APP_URL` — your local URL (e.g. `http://myapp.local`)
   - Optionally: `QUEUE_CONNECTION=redis`, `CACHE_STORE=redis`, `SESSION_DRIVER=redis`

6. **Local domain**  
   Set the desired `server_name` in `docker/nginx/default.conf`.  
   On the host, add to `/etc/hosts`:
   ```text
   127.0.0.1 myapp.local
   ```
   (replace `myapp.local` with your chosen domain.)

7. **Run migrations:**
   ```bash
   cd application && make migrate
   ```

## Makefile commands

Run from the `application/` directory:

| Command | Description |
|--------|-------------|
| `make up` | Start all containers |
| `make down` | Stop and remove containers |
| `make build` | Rebuild images |
| `make restart` | Restart containers |
| `make ps` | List containers |
| `make bash` | Shell into the `app` container |
| `make migrate` | Run migrations |
| `make install` | Install dependencies (Composer + npm + build) |
| `make test` | Run tests |
| `make tinker` | Laravel Tinker |
| `make permissions` | Fix permissions on `storage` and `bootstrap/cache` |
