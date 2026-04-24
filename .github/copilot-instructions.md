# SocOps — Social Bingo

FastAPI + HTMX + Jinja2 web app. Players get a 5×5 bingo board with social challenge prompts for in-person events.

## Build & Test

```bash
uv sync                                                               # install deps
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000      # dev server
uv run pytest                                                         # run all tests
uv run ruff check .                                                   # lint
```

Python 3.13+ required. All commands use `uv run`.

## Architecture

| Layer | File | Responsibility |
|---|---|---|
| Routes | `app/main.py` | FastAPI endpoints, session extraction |
| Service | `app/game_service.py` | Stateful `GameSession` dataclass, in-memory `_sessions` dict |
| Logic | `app/game_logic.py` | **Pure functions only** — board generation, toggle, BINGO check |
| Models | `app/models.py` | Frozen Pydantic models + `GameState` StrEnum |
| Data | `app/data.py` | Bingo square text strings |
| Templates | `app/templates/` | Jinja2 + HTMX partial components |

## Key Conventions

**HTMX routes return HTML, not JSON.** Every POST endpoint renders and returns a Jinja2 template fragment (e.g. `game_screen.html`). Never return JSON from routes.

**Immutable board in `game_logic.py`.** All functions return new lists/models — never mutate in place. `BingoSquareData` and `BingoLine` are frozen Pydantic models. Use `.model_copy(update={...})` to produce updated instances.

**Session storage is in-memory.** `_sessions: dict[str, GameSession]` in `game_service.py` holds all game state. There is no database. Sessions are keyed by a UUID stored in a signed cookie via Starlette `SessionMiddleware`.

**Game state flow:** `START ? PLAYING ? BINGO`. Only `GameSession` methods advance state; `game_logic.py` has no knowledge of `GameState`.

**Tests use class grouping.** Group related tests in a class (e.g. `class TestStartGame:`). Use `TestClient` from FastAPI for API tests; import pure functions directly for logic tests.

## Templates & Styling

- Templates live in `app/templates/`; partials (HTMX swap targets) go in `app/templates/components/`
- HTMX swap target is typically `#game-container` with `hx-swap="outerHTML"`
- CSS utilities: see [.github/instructions/css-utilities.instructions.md](.github/instructions/css-utilities.instructions.md)
- Frontend design conventions: see [.github/instructions/frontend-design.instructions.md](.github/instructions/frontend-design.instructions.md)
