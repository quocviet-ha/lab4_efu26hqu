# OrbitIndex — Expert Finder

A Flask application for collecting publicly listed experts from event pages, saving them to SQLite, and browsing the collection in a responsive dashboard.

## Requirements

- Python 3.10 or newer
- Internet access for live public pages

## Architecture

- `app.py` creates the Flask app and serves the collection dashboard and search form.
- `scraper.py` fetches public HTML, validates that submitted URLs resolve to public IP addresses, and extracts expert profiles.
- `storage.py` stores and retrieves records in SQLite.
- `templates/` and `static/` contain the dashboard HTML and CSS.
- Flask is the application dependency. Gunicorn serves the production container; SQLite and the HTML parser are included with Python.

The SQLite database defaults to `instance/experts.sqlite3`. Set `EXPERTS_DATABASE` to change its location. The container stores the database at `/data/experts.sqlite3`; mount persistent storage at `/data` to retain records.

## Run locally

From this directory on Windows:

```shell
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python app.py
```

On macOS or Linux, activate the environment with `source .venv/bin/activate`.

Open <http://127.0.0.1:5000>. The default form URL is the Space Foundation “State of Space” event page. The parser recognizes Space Foundation speaker cards and simple public pages with a “Speakers” or “Experts” section containing name headings followed by role-and-organization paragraphs. The source page must expose its speakers in server-returned HTML; JavaScript-only pages need a browser-based parser before they can be supported.

Set `FLASK_SECRET_KEY` to a deployment-specific value if enabling Flask features that sign cookies or sessions. The default application does not require a secret for its current routes. The Flask development server is for local use; the container uses Gunicorn.

## Collection behavior

- **Retain & add** keeps the existing collection and appends new experts. Duplicate names from the same organization are ignored.
- **Replace collection** uses a single SQLite transaction. If the page fetch or save fails, the previous collection stays intact.
- A page with no matching speakers does not modify saved data.
- Each expert shows their name, role, organization, and source page.
- URLs must use HTTP or HTTPS and resolve only to public IP addresses. Requests have a timeout and a 2 MB page limit.

The initial form accepts 1–100 experts per page (default 12). The first version focuses on the public-page collection workflow; no login or remote multi-user deployment is included.

## Run tests

```shell
python -m unittest discover -s tests -v
```

Tests cover speaker extraction, URL validation, record limits, retain/replace storage semantics, failure safety, restart persistence, and rendered browser states. They use local fixtures and do not scrape the live website.

## Build and run the container

Docker is not required on the developer's laptop. GitHub Actions builds and tests the image on a GitHub-hosted Ubuntu runner. To build or run it in another Docker-enabled environment:

```shell
docker build -t expert-finder .
docker run --rm -p 8000:8000 -v expert-finder-data:/data expert-finder
```

Open <http://127.0.0.1:8000>. Docker Compose is unnecessary for this single-service application.

## Continuous integration and image publication

`.github/workflows/container.yml` runs the unit tests, builds the Docker image, starts the container, and checks its HTTP response. GHCR publication is a separate manual workflow dispatch on the default branch and occurs only after those checks pass.

The image links to `quocviet-ha/lab4_efu26hqu` with an OCI source label. GHCR creates a new package as private by default, and the linked package inherits repository access. Because the repository itself is public, repository read access is broad; package visibility and inherited access are separate settings.

The checked-in configuration does not include `.venv`, local SQLite data, environment files, or credentials.
