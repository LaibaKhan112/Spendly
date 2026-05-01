# Spec: Login and Logout

## Overview
Implement credential-based login and session-backed logout for Spendly. This step wires
up `POST /login` to validate an email/password pair against the database, writes the
authenticated user's ID into a Flask session cookie, and redirects to the profile page
on success. `GET /logout` clears the session and sends the user back to the landing page.
Together these two routes complete the authentication loop started by the registration
step and are a prerequisite for all protected routes that follow.

## Depends on
- Step 01 — Database Setup (`users` table, `get_db()`)
- Step 02 — Registration (`create_user()`, `get_user_by_email()`, hashed passwords in DB)

## Routes
- `POST /login` — validates credentials, sets session, redirects on success — public
- `GET /logout` — clears session, redirects to landing page — public (no auth check needed)

## Database changes
No schema changes. One new helper function added to `database/db.py`:
- `get_user_by_id(user_id)` — fetches a `sqlite3.Row` for the given id, or `None` if not found

## Templates
- **Modify:** `templates/login.html` — ensure the form has `method="POST"` and
  `action="{{ url_for('login') }}"`, and renders an `{% if error %}` block for
  inline error messages (same pattern as `register.html`)

## Files to change
- `app.py` — add `POST` to the `/login` route; import `check_password_hash` from
  `werkzeug.security`; import `session` from `flask`; import `get_user_by_id` from
  `database.db`; implement the `GET /logout` route body
- `database/db.py` — add `get_user_by_id(user_id)` function
- `templates/login.html` — add `method="POST"`, `action="{{ url_for('login') }}"`,
  and the `{% if error %}` block

## Files to create
None

## New dependencies
No new dependencies

## Rules for implementation
- No SQLAlchemy or ORMs
- Parameterised queries only — never f-strings or string concatenation in SQL
- Passwords verified with `werkzeug.security.check_password_hash` — never compare plaintext
- Use CSS variables — never hardcode hex values
- All templates extend `base.html`
- Session key must be exactly `user_id` (integer) — no other session shape
- Validation order for `POST /login` (re-render `login.html` with the `error` variable on failure):
  1. Either field empty → `"Email and password are required."`
  2. No user found for that email → `"Invalid email or password."`
  3. Password does not match hash → `"Invalid email or password."` (same message — no account enumeration)
- On successful login → `session['user_id'] = user.id` then `redirect(url_for('profile'))`
- `GET /logout` → `session.clear()` then `redirect(url_for('landing'))`
- Do NOT implement any login-required guard (`@login_required`) at this step — that belongs in Step 4

## Definition of done
- [ ] Submitting valid credentials sets a session cookie and redirects to `/profile`
- [ ] Submitting an unknown email re-renders the login form with `"Invalid email or password."`
- [ ] Submitting the correct email with a wrong password re-renders the form with `"Invalid email or password."`
- [ ] Submitting with either field empty re-renders the form with `"Email and password are required."`
- [ ] `GET /login` still renders the blank form with no error shown
- [ ] Visiting `/logout` clears the session and redirects to `/` (landing page)
- [ ] After logout, the session cookie no longer contains `user_id`
- [ ] `get_user_by_id()` returns the correct row when called with a valid id and `None` for an unknown id
- [ ] App starts without errors after all changes
