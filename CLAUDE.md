# CLAUDE.md

Flaskr is a small blog built with Flask and SQLite. See README.md for the pages and tasks.

## Rules

1. **Run the tests before and after every change.** Note what fails first, so you can tell what your change fixed or broke.
2. **Never edit a test to make it pass.** Fix the code instead. A test may change only if the user asks for different behaviour, and you must say so.
3. **Keep every change as small as possible.** Change only what the task needs, with no unrelated cleanups.

## How to run

Needs Python 3.10 or newer.

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[test]"
flask --app flaskr init-db    # deletes all data and recreates the tables
flask --app flaskr seed-db    # adds demo users alice / bob and 13 posts
flask --app flaskr run --debug --port 5001
```

Open http://127.0.0.1:5001 (macOS uses port 5000 for itself). Demo logins: `alice` / `alice123`, `bob` / `bob123`.

## How to test

```bash
pytest                                  # everything
pytest tests/test_bug1_pagination.py    # one file
```

Every test should pass.

## The files in flaskr/

- `__init__.py`: creates the app and registers the blueprints and database commands.
- `auth.py`: register, log in, log out, and the `login_required` check.
- `blog.py`: the views for list (with search), detail, create, update, delete, like and comment.
- `db.py`: opens the SQLite connection and defines the `init-db` and `seed-db` commands.
- `pagination.py`: turns (total, page, per_page) into page count, offset and previous/next.
- `posts.py`: read queries for posts, comments, counts and search.
- `schema.sql`: creates the four tables: `user`, `post`, `comment`, `post_like`.
- `templates/`: Jinja HTML pages. `base.html` is the layout; `auth/` and `blog/` hold the page templates.
- `static/style.css`: the site styling.

## Lessons from past bugs

- **Counting related rows:** never `LEFT JOIN` two one-to-many tables (`comment` and `post_like`) and then `COUNT`, because the rows multiply. Count each in its own subquery, and reuse `POST_COLUMNS` in `posts.py`.
- **Pagination:** round the page count up (`math.ceil`), take the offset from the page's own `per_page`, and calculate the page count in one place (`Page.pages`).
- **SQL:** pass user input as `?` parameters. Only fixed constants such as `POST_COLUMNS` may go into an f-string.
