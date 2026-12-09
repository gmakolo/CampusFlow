# CampusFlow

CampusFlow is a collaborative Python command-line ticket manager for recording and tracking campus complaints. The current application combines ticket workflows with search, reporting, validation, and JSON storage.

## Features

- Create, list, assign, progress, and reopen tickets
- Calculate ticket priority from urgency and the number of affected users
- Search by title and filter by category, status, and priority
- View queue and quality reports
- Validate ticket data and save or load JSON files
- Run a repeatable demonstration with fictional in-memory data

## Technology

- Python 3.10 or newer
- Python standard library; no third-party packages required
- JSON file storage
- `unittest`

## Run locally

```bash
git clone https://github.com/gmakolo/CampusFlow.git
cd CampusFlow
python3 main.py
```

On Windows, run `py main.py`. To launch the included fictional demo:

```bash
python3 main.py --demo
```

## Tests

Run the implemented-feature test suite:

```bash
python3 -m unittest discover -s tests -v
```

Separate integration checks are in `integration_checks/`; see [the integration contracts](docs/integration-contracts.md) for their scope and current limitations.

## Project status

CampusFlow is a command-line application, not a web service or REST API. The project was developed collaboratively; see the repository history and documentation for the contribution and integration context. The follow-up-note menu adapter still depends on an interface that is not present in this repository, and the integration notes describe that remaining gap. The implemented ticket workflows and JSON storage are available independently.

No screenshots are included because this application runs in a terminal.
