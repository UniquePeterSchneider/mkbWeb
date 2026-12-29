# Recipe Manager

Small Flask + SQLite recipe web application.

## Features

- One SQLite table: `entries`
- Two fixed access modes:
  - **Editor**: protected by an editor password; can search, create, edit, and delete recipes
  - **Read Only**: no password; can search and view recipes
- Live substring search across both `entries.name` and `entries.text`
- Markdown stored in `entries.text`
- Live Markdown preview while editing
- Sanitized Markdown HTML when displayed
- Bootstrap 5 loaded from jsDelivr
- SQLite database path can be placed on persistent hosted storage via `DATABASE_PATH`

## Run locally

Set an editor password first:

```bash
export EDITOR_PASSWORD='your-editor-password'
export SECRET_KEY='replace-with-a-random-secret'
```

Install dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Start the application:

```bash
python app.py
```

Then open `http://127.0.0.1:5000`.

By default the SQLite database is `/var/data/mkb-recipes.db`, suitable for a Render persistent disk. You can override this path with the `DATABASE_PATH` environment variable, for example:

```text
DATABASE_PATH=/var/data/mkb-recipes.db
```

## Login behavior

The login screen provides:

- **Editor password + Login**: starts an editor session.
- **Enter Read Only**: starts a read-only session immediately, without a password.

There is no reader password and no user table.

## Markdown

Recipe descriptions are stored as Markdown text. The edit view has a Markdown input and a live preview. Displayed Markdown is sanitized before being inserted into the page.


## Recent UI behavior

- Success messages such as "Recipe saved." and "Recipe deleted." automatically disappear after 3 seconds.
- Editor mode includes a Rename button next to New. Rename opens a small modal and preserves the current search phrase.
- The current search phrase is carried through create, rename, edit/save, and delete redirects, so it remains in the search box after those operations.
