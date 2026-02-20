# FlaskAuthAPP

A simple Flask authentication app with registration and login using SQLite, SQLAlchemy, and bcrypt password hashing.

## Project Overview

This project demonstrates a basic authentication flow:
- Register a new user
- Login with existing credentials
- Access a protected dashboard route
- Store users in SQLite with hashed passwords

## Features

- Flask + Flask-SQLAlchemy integration
- SQLite database (`charlie.db` in Flask `instance` folder)
- Bcrypt password hashing
- Server-side registration validation:
  - Name required (whitespace-only values rejected)
  - Email required
  - Password required
  - Password length must be at least 6 characters
  - Duplicate email detection
- Flash messages for success/error flows

## Project Structure

- `app.py` - main Flask app, model, and routes
- `templates/` - HTML templates
  - `base.html`
  - `index.html`
  - `login.html`
  - `register.html`
  - `dashboard.html`
- `instance/` - SQLite DB location created by Flask
- `requirements.txt` - Python dependencies
- `Procfile` - startup command for Render
- `render.yaml` - optional Render Blueprint config

## Run Locally

1. Create and activate virtual environment:

   Windows PowerShell:
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Run app:

   ```bash
   python app.py
   ```

4. Open in browser:

   - `http://127.0.0.1:5000`

## Deployment on Render

### Option A: Standard Web Service

1. Push repository to GitHub.
2. In Render, create a new **Web Service** from the repo.
3. Set:
   - Build Command: `pip install -r requirements.txt`
   - Start Command: `gunicorn app:app`
4. Add environment variables:
   - `SECRET_KEY` (strong random value)
   - Optional `DATABASE_URL`

### Option B: Using `render.yaml` Blueprint

1. Keep `render.yaml` in repo root.
2. Use **New + > Blueprint** in Render and select repository.

### SQLite Notes for Render

- SQLite must be stored on a persistent disk path to keep data after deploys.
- This repo uses `sqlite:////var/data/charlie.db` in `render.yaml` by default.
- Attach a persistent disk in Render mounted at `/var/data`.

## Validation Behavior

On `/register`, invalid submissions are rejected server-side with flash errors and redirect back to `/register`.
Successful registration redirects to `/login` with a success flash.

## Security Note

Replace the default `SECRET_KEY` with an environment variable value in production.
