# FastAPI Beginner

A hands-on learning project for [FastAPI](https://fastapi.tiangolo.com/) — a small blog application (users & posts) built to explore core FastAPI concepts by actually using them.

## Concepts covered

- **Routers & CRUD** — `routers/users.py`, `routers/posts.py` with validation, pagination, and correct status codes
- **Authentication** — `auth.py` with password hashing (pwdlib/Argon2), OAuth2 password flow, and JWT access tokens (PyJWT)
- **Async database** — SQLAlchemy 2.0 async + aiosqlite (`database.py`, `models.py`) with relationships and eager loading
- **Pydantic schemas** — request/response models and validation (`schemas.py`)
- **Settings & secrets** — `pydantic-settings` with a `.env` file (`config.py`)
- **Server-rendered pages** — Jinja2 templates, static files, and media uploads (`templates/`, `static/`, `media/`, `image_utils.py`)
- **Error handling** — custom exception handlers for both API and web routes
- **Extras** — lifespan events, password-reset tokens with email (aiosmtplib), image processing (Pillow)

## Project structure

```
main.py          # App entry point: routers, web pages, exception handlers
routers/         # API routes (users, posts)
models.py        # SQLAlchemy models (User, Post, PasswordResetToken)
schemas.py       # Pydantic request/response schemas
auth.py          # Password hashing, JWT tokens, OAuth2 dependencies
database.py      # Async engine, session, and DB dependency
config.py        # Settings loaded from .env
email_utils.py   # Email sending helpers
image_utils.py   # Profile picture upload/processing
populate_db.py   # Seed the DB with demo users and posts
templates/       # Jinja2 HTML templates
static/, media/  # CSS/JS and user-uploaded files
```

## Getting started

Requires Python 3.9+ and [uv](https://docs.astral.sh/uv/).

```bash
# 1. Install dependencies
uv sync

# 2. Create a .env file from the example and fill in the values
cp .env.example .env
# SECRET_KEY is required — generate one with: openssl rand -hex 32

# 3. Run the dev server
uv run fastapi dev
```

Then open:

- App: http://localhost:8000
- Interactive API docs: http://localhost:8000/docs

Optionally, seed the database with demo data:

```bash
uv run python populate_db.py
```

> **Note:** password reset isn't wired up to a real mail service yet. To test that flow, set the `MAIL_*` values in `.env` to an SMTP provider — [Mailtrap](https://mailtrap.io/) is a convenient option since it catches emails in a sandbox inbox — or run a local server like [Mailpit](https://github.com/axllent/mailpit). Without it, password-reset emails will fail to send.

---

Built for learning — expect the code to change as new concepts get explored.
