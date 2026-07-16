# Gigacomm — Senior Software Engineer Coding Challenge

Welcome, and thanks for taking the time to do this. This is a small, self-contained
take-home exercise. It should take roughly **2–4 hours**. We are not looking for a
production system — we want to see how you design, test, and document a small back-end
service, and how you work with AI-assisted tooling.

Please read the whole brief before you start.

---

## The scenario

You are building the back-end for **"Tony's Pizzeria"**, a small pizza shop that wants a
simple ordering API. Customers browse the menu, place an order for one or more pizzas,
and can check on or cancel their order while it is still being prepared.

Your job is to build that API.

---

## What to build

A small HTTP **API in Python using [FastAPI](https://fastapi.tiangolo.com/)**, backed by
an **in-memory store** (a plain Python data structure is fine — no external database),
and runnable with **Docker**.

### Functional requirements

1. **Browse the menu**
   - Return the list of available pizzas. Each pizza has a name and a base price.
   - Pizzas come in sizes: `small`, `medium`, `large`. Assume large is more expensive
     than medium, which is more expensive than small — you decide the exact pricing rule.

2. **Place an order**
   - An order is a list of line items. Each line item is: a pizza, a size, and a quantity.
   - The customer chooses **pickup** or **delivery**. Delivery adds a flat delivery fee.
   - The server calculates the total price. **Do not trust a price sent by the client** —
     the server is the source of truth for pricing.
   - A new order starts in status `PENDING`.

3. **Retrieve orders**
   - Get a single order by its id.
   - List all orders.

4. **Update / cancel an order**
   - An order can be **cancelled** only while it is `PENDING`.
   - Once an order is `CONFIRMED` it can no longer be changed or cancelled.
   - Provide a way to move an order from `PENDING` to `CONFIRMED`.

### Status flow

```
PENDING ──confirm──▶ CONFIRMED
   │
   └───cancel────▶ CANCELLED
```

### Validation and error handling

Think about what can go wrong and return sensible HTTP responses. For example:

- Ordering a pizza or size that isn't on the menu.
- A quantity that is zero, negative, or not a whole number.
- An empty order (no line items).
- Fetching, cancelling, or confirming an order that doesn't exist.
- Cancelling or changing an order that is no longer `PENDING`.

You choose the exact status codes and error shape — just be consistent and clear.

---

## What we are assessing

This is a senior role, so we care as much about **how** you build it as **what** you build.

- **Design & structure** — clear boundaries between the web layer, business logic, and
  storage. Code that is easy to read and change.
- **Correctness** — the pricing, validation, and status rules actually work.
- **Testing** — meaningful **automated tests**. We'd expect both **unit tests** (pricing,
  validation, domain rules) and **integration/API tests** (hitting the endpoints).
  Show us how you think about test coverage, not just that tests exist.
- **Runs cleanly** — we can build and run it with Docker by following your README.
- **Documentation** — clear, honest, concise.
- **Use of AI tooling** — see below.

We are **not** assessing: authentication, a real database, a front-end, payments,
or deployment infrastructure. Keep it in scope. If you're spending time on those,
you've gone too far.

---

## Using AI tools

AI-assisted engineering is a core part of how we work at Gigacomm. **You are encouraged
to use agentic coding tools** (e.g. Claude Code, Codex, Copilot). Using them well is a
positive signal, not a negative one.

There is a [`CLAUDE.md`](./CLAUDE.md) file in this repo with context and hints — that's
the kind of file agentic tools read for project context. Feel free to use it, extend it,
or add your own.

In your submission, include a short note (a few sentences to a page) on **how you used
AI**: which tools, roughly what you delegated to them, what you did yourself, and anything
you had to correct or push back on. We're interested in your judgement, not just output.

---

## What to submit

Please provide:

1. **Your code** — the FastAPI service and its in-memory store.
2. **Your tests.**
3. **A `Dockerfile`** (and a `docker-compose.yml` if you like) so we can run it.
4. **Your own project README** — replace or extend this file with instructions to:
   - build and run the service (Docker, and locally if you want),
   - run the tests,
   - and a short write-up of your **design decisions and trade-offs**: what you'd do
     differently with more time, and anything you deliberately left out.
5. **Your AI-usage note** (can live in the README or a separate `AI_NOTES.md`).

### How to submit

Unless we've agreed otherwise, push your solution to a **private Git repository** and
share access with your interviewers, or send a zip. Please **don't** open a public fork of
this repo.

---

## Getting started

There's no scaffolding on purpose — how you lay out the project is part of what we're
looking at. A typical setup:

```bash
# from your project root
python -m venv .venv && source .venv/bin/activate
pip install fastapi uvicorn pytest httpx

# run the app (once you've created it)
uvicorn app.main:app --reload

# run the tests
pytest
```

FastAPI serves interactive API docs at `http://localhost:8000/docs` once it's running.

Good luck — and enjoy. If anything in this brief is unclear, make a sensible assumption,
write it down in your README, and keep moving.
