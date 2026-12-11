# CLAUDE.md

Flaskr is a small blog built with Flask and SQLite. See README.md for the pages and tasks.

## Commands

Needs Python 3.10 or newer.

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[test]"
flask --app flaskr init-db    # deletes all data and recreates the tables
flask --app flaskr seed-db    # adds demo users and posts; run once after init-db
flask --app flaskr run --debug --port 5001   # macOS often uses port 5000
pytest
```

## Layout

- `flaskr/blog.py`: views. `flaskr/auth.py`: login and registration.
- `flaskr/posts.py`: read queries for posts.
- `flaskr/pagination.py`: page count, offset, previous/next.
- `flaskr/db.py`, `flaskr/schema.sql`: database connection and tables.
- `tests/`: pytest tests; shared fixtures in `conftest.py`.

## Steps for fixing a bug

1. **Reproduce it** in the running app.
2. **Run the tests.** Note which fail before you change anything.
3. **Narrow it down.** Read one failure and find the code it reaches.
4. **Explain the cause** before editing.
5. **Make the smallest fix** and review the diff.
6. **Prove it.** Run all tests, then check the app. If no test caught the bug, add one that does.

## Rules that prevent past bugs

### Counting related rows

Never `LEFT JOIN` two one-to-many tables (such as `comment` and `post_like`) in one query and then `COUNT`. The rows multiply: 3 comments and 2 likes become 6 rows, so both counts show 6.

- Count each table in its own subquery.
- For posts, reuse `POST_COLUMNS` in `flaskr/posts.py`, so the home page and the post page share one definition.
- Test with a post that has several comments **and** several likes, using different numbers of each.

### Pagination

- Round the page count up: `math.ceil(total / per_page)`. Floor division drops the last partial page.
- Compute the offset from the page's own `per_page`, not `DEFAULT_PAGE_SIZE`. The home page uses a different size.
- Calculate the page count in one place only (`Page.pages`).
- Test with a total that does not divide evenly, and check that every item appears exactly once across all pages.

## Conventions

- Pass user input to SQL as `?` parameters. Only fixed constants such as `POST_COLUMNS` may go into an f-string.
