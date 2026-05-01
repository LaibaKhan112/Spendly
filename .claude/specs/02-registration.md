# Spec: Registration

## Overview
Implement the user registration flow for Spendly. This step wires up the `POST /register`
route to validate form input, create a new user record in the database, and redirect to
the login page on success. It also introduces two database helper functions —
`create_user` and `get_user_by_email` — that the route depends on. No session is created
at this step; session management is deferred to the login step.

## Depends on
- Step 01 — Database Setup (`users` table, `get_db()`, `init_db()`, `seed_db()`)

## Routes
- `POST /register` — validates form input, creates user, redirects on success — public

## Database changes
No schema changes. Two new helper functions added to `database/db.py`:
- `create_user(name, email, password)` — hashes the password, inserts a new row into `users`, returns the new user id
- `get_user_by_email(email)` — fetches a `sqlite3.Row` for the given email, or `None` if not found

## Templates
- **Modify:** `templates/register.html` — replace the hardcoded `action="/register"` with `action="{{ url_for('register') }}"`. No other structural changes; the `{% if error %}` block and all form fields are already correct.

## Files to change
- `app.py` — add `POST` method to the `/register` route; add imports (`request`, `redirect`, `url_for`); set `app.secret_key`; call `get_user_by_email` and `create_user` from `database.db`
- `database/db.py` — add `create_user()` and `get_user_by_email()` functions
- `templates/register.html` — update form action to use `url_for('register')`

## Files to create
None

## New dependencies
No new dependencies

## Rules for implementation
- No SQLAlchemy or ORMs
- Parameterised queries only — never f-strings or string concatenation in SQL
- Passwords hashed with `werkzeug.security.generate_password_hash` before being stored — never store plaintext
- Use CSS variables — never hardcode hex values
- All templates extend `base.html`
- `app.secret_key` must be set in `app.py` (a hardcoded dev string is fine; add a comment that it must come from an env var in production)
- Do NOT create a session cookie after registration — that is handled in the login step
- Validation order (re-render `register.html` with the `error` variable on failure):
  1. Any field empty → `"All fields are required."`
  2. Password shorter than 8 characters → `"Password must be at least 8 characters."`
  3. Email already in database → `"An account with that email already exists."`
- On success → `redirect(url_for('login'))`

## Definition of done
- [ ] Submitting the form with valid new credentials creates a row in `users` with a hashed password (not plaintext)
- [ ] Submitting with a duplicate email re-renders the form with the duplicate-email error message
- [ ] Submitting with any empty field re-renders the form with the required-fields error message
- [ ] Submitting with a password under 8 characters re-renders the form with the password-length error message
- [ ] Successful registration redirects the browser to `/login`
- [ ] `GET /register` still renders the blank form (no error shown)
- [ ] Stored password hash starts with `scrypt:` or `pbkdf2:` — confirmed by querying `spendly.db` directly
- [ ] App starts without errors after changes
