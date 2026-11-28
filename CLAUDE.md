# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

Spendly is a Flask-based personal expense tracker, built as a step-by-step teaching project. Comments in the code (e.g. `# Step 3`, `# coming in Step 7`) mark features that are intentionally not yet implemented — this is a scaffold being filled in incrementally, not a finished app with bugs.

## Commands

```bash
# Activate the virtualenv (Windows Git Bash)
source venv/Scripts/activate

# Install dependencies
python -m pip install -r requirements.txt
# Note: pip.exe may be blocked by Device Guard on this machine — use `python -m pip`, not `pip`.

# Run the dev server (http://127.0.0.1:5001)
python3 app.py

# Run tests
pytest
```

There is no build step, linter, or bundler configured — it's server-rendered Jinja2 templates with plain CSS/JS.

## Architecture

- **`app.py`** — the entire backend. All routes are defined here directly on a single `Flask(__name__)` app; there are no blueprints, no config module, and no models/ORM layer. Working routes (`/`, `/register`, `/login`, `/terms`, `/privacy`) just `render_template(...)`. Placeholder routes (`/logout`, `/profile`, `/expenses/add`, `/expenses/<id>/edit`, `/expenses/<id>/delete`) return plain-text stubs and are meant to be implemented in later steps — don't "fix" them into real behavior unless asked.
- **`database/db.py`** — intended to hold `get_db()` (SQLite connection with `row_factory` and foreign keys enabled), `init_db()` (`CREATE TABLE IF NOT EXISTS` statements), and `seed_db()` (sample data). Currently an empty stub; SQLite is the planned storage, no ORM.
- **`templates/base.html`** — the shared shell (navbar + footer), loads `static/css/style.css` and `static/js/main.js`, and declares `{% block title %}`, `{% block head %}`, `{% block content %}`, `{% block scripts %}`. Every other template extends this with `{% extends "base.html" %}` and fills those blocks. Nav/footer links use `url_for(<endpoint>)`, not hardcoded paths.
- **`static/css/style.css`** — single global stylesheet. Design tokens (colors, fonts, radii) are CSS custom properties defined once in `:root` at the top (`--ink`, `--paper`, `--accent`, `--radius-md`, etc.) — reuse these rather than hardcoding new colors/values. Fonts are DM Serif Display (headings) and DM Sans (body), loaded via Google Fonts in `base.html`.
- **`static/js/main.js`** — currently empty; meant for shared client-side JS as features are built. Page-specific JS (e.g. the "how it works" modal on the landing page) lives inline in that template's `{% block scripts %}` instead.
- No JS framework and no external frontend dependencies are used anywhere — vanilla JS only, per explicit project direction (see the landing-page modal implementation in `templates/landing.html` for the established pattern: plain `addEventListener`, no libraries).

## Conventions worth following

- When adding a page, extend `base.html` and match the structural/style conventions of an existing similar template (e.g. `terms.html`/`privacy.html` share a pattern; `landing.html` has its own hero/features/CTA sections).
- Keep changes scoped to what's asked — several past prompts in this project explicitly restrict edits to one section/file ("do not modify anything else on the page"); treat that as the norm, not the exception, for incremental UI changes here.
