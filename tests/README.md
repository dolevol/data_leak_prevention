# Tests - what to run, and what each command proves

74 tests in three layers. Each layer answers a different question, and the commands below are
grouped by those questions - which is also the clearest way to explain them.

## The map

| Marker | Files | Tests | Needs | The question it answers |
|--------|-------|-------|-------|-------------------------|
| `unit` | `test_engines.py` (16), `test_policy.py` (8) | 24 | nothing | Are the **matching rules** right? Whole words, case, symbols, thresholds, OR, one pass per scan |
| `integration` | `test_datatypes.py` (20), `test_datasets.py` (11), `test_scan.py` (13) | 44 | PostgreSQL | Does the **API keep its contract**? Status codes, validation, the delete policies the database enforces, scan verdicts |
| `performance` | `test_performance.py` | 6 | 5 none, 1 PostgreSQL | Does it **stay exact and fast at the largest size**? A 1,000,000-character text against up to 20,000 keywords |

Every performance test is also marked `unit` or `integration`, so `pytest -m unit` runs 29 and
`pytest -m integration` runs 45.

Overlap is deliberate and small: **edge cases** live in the unit layer (fast, many cases), **wiring**
in the integration layer (one case per connection is enough), **size** in the performance layer.

---

## Question A - does the system run the way it would in production?

```bash
docker compose up -d --build
```

Builds the API image from the `runtime` stage of the `Dockerfile` and starts two containers:
PostgreSQL, then the API once the database reports healthy. `-d` (detached) returns the terminal;
the containers keep running in the background.

```bash
./scripts/demo.sh
```

Does what a real client would: sends `curl` requests to the running API. It creates two Data Types
and a Data Set, runs a scan that matches and one that does not, and checks the 422 on invalid input
and the 409 that protects a Data Type in use. It therefore needs the previous command to be running.

## Question B - is the code correct? The fast loop while developing

```bash
python3.12 -m venv .venv
```

Creates a **virtual environment**: a `.venv` folder with its own Python and packages, isolated from
the system's Python, so the project's packages never mix with anything else. Once per clone.

```bash
. .venv/bin/activate
```

Activates it **in the current terminal only** - the prompt starts with `(.venv)`. Every new terminal
needs it again.

```bash
pip install -r requirements-dev.txt
```

Installs into the environment what the service needs at runtime, plus pytest, pytest-asyncio and httpx.

```bash
pytest -m unit
```

Runs the 29 tests that need no database: the engines, the policy, and the core performance
scenarios. Under a second; works with Docker switched off.

```bash
pytest -v
```

Runs all 74. The integration tests connect to PostgreSQL **in the container**, through
`localhost:5432`, using a separate `dlp_test` database (created by `scripts/init_test_db.sql` when the
database volume is first initialised), so `docker compose up` must be running first. Each test drops
and recreates the schema, so the tests never depend on one another or on development data.

## Question C - does it work the same on every machine?

```bash
docker compose run --rm --build test
```

The same 74 tests, but **inside a container** built from the `test` stage of the `Dockerfile`, with
Python 3.12 and the exact pinned versions - no virtual environment needed. `--build` makes sure the
image has the tests as they are now (without it, compose reuses an older image); `--rm` deletes the
finished container. This is exactly the command CI runs on every push
(`.github/workflows/tests.yml`).

---

## More

```bash
pytest -m integration                  # the 45 that need PostgreSQL
pytest -m performance                  # the 6 scale scenarios, with a timing table at the end
pytest -m performance --perf-report    # also writes tests/perf_report/: the scanned text + an input/output report
pytest -k whole_word                   # only tests whose name contains "whole_word"
pytest -x                              # stop at the first failure
```

`--perf-report` writes the generated 1,000,000-character text and, per scenario, the Data Set, every
`match_count` returned, the independently computed expected count and the time, plus a `grep`
command to recount a keyword without this service. The folder is gitignored.

## In one sentence, for an interview

> "Three checks: `compose up` and `demo.sh` show the system working end to end, as a client would
> meet it; pytest in a virtual environment is the fast loop while developing; and the same tests
> inside a container prove the result is identical on every machine - which is what CI runs."

What is deliberately not here: no load test with concurrent clients (the performance tests time one
request; Locust or k6 would measure throughput), no race-condition test (the shared engines are safe
because they hold no state, which is shown in the code rather than in a test), and no property-based
testing (Hypothesis).
