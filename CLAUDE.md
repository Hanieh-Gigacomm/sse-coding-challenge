# Project context for AI coding assistants

This file gives an agentic coding tool (Claude Code, Codex, etc.) the context it needs to
help build this challenge. You can use it as-is, edit it, or add to it — treat it as yours.

## What we're building

A small **Pizza Ordering API** for a fictional pizzeria ("Tony's Pizzeria"). See
[`README.md`](./README.md) for the full brief — that is the source of truth for
requirements. This file just captures the shape of the work.

- **Language:** Python (3.11+).
- **Framework:** FastAPI, served with Uvicorn.
- **Storage:** in-memory only. A dict/repository object is fine. **No external database.**
- **Packaging:** runs in Docker.

## Suggested layout

This is a suggestion, not a rule — a clean structure you can defend is what matters.

```
app/
  main.py          # FastAPI app + route wiring
  api/             # request/response models + routers (the web layer)
  domain/          # pizzas, orders, pricing, status rules (the business logic)
  store/           # in-memory repository (the storage layer)
tests/
  unit/            # pricing, validation, status transitions
  integration/     # API-level tests via FastAPI's TestClient / httpx
Dockerfile
requirements.txt   # or pyproject.toml
README.md
```

## Design principles to follow

- **Keep the layers separate.** The web layer (FastAPI routers, Pydantic models) should
  not contain business logic. Pricing and status rules live in `domain/` and are testable
  without spinning up the API.
- **Server owns pricing.** Never trust a total sent by the client — compute it.
- **Model the status flow explicitly.** `PENDING → CONFIRMED` and `PENDING → CANCELLED`.
  Invalid transitions should be rejected clearly.
- **Fail clearly.** Validation errors → 4xx with a helpful message. Missing resources →
  404. Be consistent about the error shape.

## Testing expectations

- **Unit tests** for pricing, validation, and status transitions — these need no HTTP.
- **Integration/API tests** that exercise the endpoints end to end using FastAPI's
  `TestClient` (or `httpx`), covering both happy paths and the important error cases.
- Aim for tests that document behaviour, not just chase a coverage number.

## Handy commands

```bash
# local dev
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload        # http://localhost:8000/docs

# tests
pytest -q

# docker
docker build -t pizza-api .
docker run -p 8000:8000 pizza-api
```

## Keep it in scope

Do **not** add: authentication, a real/persistent database, a front-end, payment
processing, or deployment/IaC. If the assistant suggests these, decline — they're out of
scope for this exercise. Prefer a small, clean, well-tested service over a big one.
