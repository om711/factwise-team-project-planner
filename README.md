# Team Project Planner

A Django implementation of the team project planner: APIs for users, teams, boards and tasks,
built as concrete classes extending the supplied base classes. Data is persisted to JSON files
in `db/`, and boards export to a readable `.txt` report in `out/`. The same APIs can be used
from Python, over HTTP, from the command line, or through a small web UI.

## Quick start

```bash
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -r requirements.txt                        # Django only (tested: 4.2.20, 5.2.7)

python manage.py test                                  # 75 tests
python manage.py runserver                             # UI at http://127.0.0.1:8000/, API under /api/
python manage.py planner create_user '{"name": "asha", "display_name": "Asha Rao"}'
python manage.py planner --list                        # every API callable from the CLI
```

Python 3.10+ (tested on 3.13). The zip ships `db/` and `out/` empty; they fill up at runtime.

## Structure

```
user_base.py, team_base.py, project_board_base.py   supplied interfaces (unchanged)
planner/
  services/   users.py, teams.py, boards.py          concrete API classes: all business rules
              exporter.py                            board -> .txt report
  core/       validation.py                          declarative request parsing
              storage.py                             JSON-file collections + in-memory indexes
              errors.py                              exception types (each knows its HTTP status)
  api/        routes.py                              one table listing every operation
              views.py, urls.py                      thin HTTP layer generated from that table
  management/commands/planner.py                     CLI generated from the same table
  templates/planner/app.html                         web UI (plain HTML/CSS/JS)
  tests/
teamplanner/                                         Django settings and root URLs
```

Dependencies point one way: `api → services → core`. The services never import Django.

## Design choices and why

**Django as a thin shell, services as the core.** The base classes define a JSON-string API,
not an HTTP one, so the rules belong in plain Python classes that can be called and tested
directly. Django provides the HTTP endpoints, the CLI command, settings and the test runner.
Views only pass the raw body in and return the service's JSON out, so no rule is written twice.

**JSON files instead of the Django ORM or SQLite.** The brief asks for local file storage with a
format of my choosing. JSON is human-readable, needs no extra dependency, and keeps the
persistence decision visible in one ~300-line module instead of hidden inside a database. I use one
file per collection (`users`, `teams`, `boards`, `tasks`); team membership lives inside the team
record.

**In-memory indexes for performance.** Each file is loaded once, and lookup tables are rebuilt
from it: unique name → id, team → boards, board → tasks, user → teams, user → tasks. Duplicate
checks and listings are O(1) or O(result size), and no read touches the disk. A plain JSON store
would otherwise rescan every record on each request.

**Write first, then update memory.** Every change is written to a temp file, flushed, fsynced and
swapped in with `os.replace`. Memory and indexes change only after that succeeds. A failed write
raises an error and leaves memory, indexes and the old file untouched. Every API changes exactly
one collection, so one atomic file swap makes each call all-or-nothing without multi-file
transactions. A single lock around each call stops two requests from passing the same
"is this name free?" check.

**Validation as data.** Each API declares its fields in a few lines
(`Field("name", NAME, max_len=64)`), and one parser enforces type, required, length, choices
and list caps. The docstring limits sit right next to the method, and every error names the
field at fault.

**Errors that carry their own meaning.** `ValidationError` 400, `NotFoundError` 404,
`ConflictError` 409, `LimitExceededError` / `InvalidStateError` 422, `StorageError` 500. The HTTP
layer just reads each error's status, and every API response is JSON
(`{"error": {"type", "message", "field"}}`) with no stack traces or file paths.

**One route table, several front doors.** `api/routes.py` lists every operation once. URLs, the
CLI and `GET /api/` (a self-describing endpoint list) are generated from it, so they can't drift
apart.

**Creativity, kept simple.** Ids carry a prefix (`usr_…`, `team_…`, `brd_…`, `tsk_…`) so you can
tell what an id points to. The export reads like a printed status page: a progress bar, a
section per status, and a per-person workload chart. The web UI is one template with no build
step that uses only the public API, so it adds no rules of its own.

```
║  SPRINT 14 - UPI AUTOPAY                                         [ OPEN ]  ║
  PROGRESS    ██████████░░░░░░░░░░░░░░░░░░░░   33%   1/3 done
┌─ IN PROGRESS · 1 ──────────────────────────────────────────────────────────┐
│  [~] Retry scheduler                                                       │
│      → Vikram Nair (@vikram)  ·  added 23 Oct 2026  ·  moved 23 Oct 2026   │
```

## Assumptions

| Where the spec is silent or unclear | Decision | Rationale |
|---|---|---|
| `add_task` request has no board field | `board_id` is required | A task must belong to a board; adding a field breaks no documented input. |
| `add_task` shows `"user_id": "<team id>"` | Treated as the assignee's user id | Matches the field name and the docstring ("assigned to a user_id"). |
| Assignee rules | Must be a member of the board's team | Otherwise outsiders could be given a team's work. |
| Name uniqueness | Case-insensitive, whitespace collapsed | `Asha` and `asha ` would look like the same person or team. |
| Board names "unique for a team" | Closed boards still reserve their name | Exports and history stay unambiguous. |
| Display name limit (64 on create, 128 on update) | Applied exactly as each docstring says | Following the contract literally is safer than guessing which one is a typo. |
| `update_user` sends `name` | Allowed only if unchanged | "User name cannot be updated", but clients often send the whole object back. |
| `describe_user` returns `description` | Filled with the display name | Users have no description field. |
| "Cap the max users to 50" | 50 ids per request **and** 50 members per team (admin included) | Reads naturally both ways; the stricter reading is safer. |
| Team admin | Must exist, is always a member, can't be removed | A team with no valid admin makes no sense. |
| Removing a member with unfinished tasks | Refused | Their tasks would otherwise stay assigned to someone outside the team. |
| Tasks on a CLOSED board | Read-only | Keeps "closed ⇒ every task complete" always true. |
| Task status changes | Any of OPEN / IN_PROGRESS / COMPLETE, in any order; `"in progress"` is normalised | The spec restricts the values, not the order. |
| `creation_time` in board/task requests | Optional ISO-8601, stored as UTC; defaults to now | The docstrings include it but give no format. |
| Unknown request keys | Rejected | Typos like `dispaly_name` fail loudly instead of being silently ignored. |
| APIs with no documented return value | Return a short confirmation (e.g. `{id, added, member_count}`) | More useful than an empty string; documented keys are never removed, only added (e.g. `id` in lists). |
| Board export file name | `<name-slug>_<board-id>_<UTC-time>.txt`, made only from `[a-z0-9_-]` | Safe on every OS, blocks path tricks like `../`, and never overwrites an earlier export. |
| Web UI's kanban needs a board's tasks | Added one read-only call, `describe_board` | No required API returns a board's tasks. |

## Edge cases handled

Blank, whitespace-only and multi-line names; values at exactly the max length and one over;
wrong JSON types, malformed, non-UTF-8 and very deeply nested JSON; unknown ids for every
reference; case-insensitive duplicates; the 50-member cap at its exact boundary; duplicate ids
inside one request; all-or-nothing membership changes; closing a board twice or with unfinished
tasks; empty boards; repeated exports in the same second; corrupt data files; failed disk
writes; and parallel duplicate requests.

## Tests

`python manage.py test` runs 75 tests in temporary folders, so the real `db/` is never touched.
They check the base-class signatures, every limit at *max* and *max + 1*, bad input for every
API, the board and task lifecycles, export content and path-traversal attempts, injected
disk-write failures, restart persistence, a 20-thread race, HTTP status mapping, the CLI and the
UI page. Measured line + branch coverage of non-test code is 97%.

## Known limitations

- The lock is per process, so run one server process. Several processes would need a file lock
  or a database.
- Each write rewrites its whole collection file. That's fine at assignment scale; SQLite or an
  append-only log would be the next step.
- Export alignment assumes single-width characters. CJK or emoji text can shift a border, but
  the content stays correct.
- No authentication, since none is specified.
