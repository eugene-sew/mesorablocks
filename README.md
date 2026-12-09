<img src="ui/static/icon.svg" width="64" alt="Mesora Blocks logo">

# Mesora Blocks

**Describe a backend in plain words. A team of AI agents designs it, builds it, tests it and runs it.**

Mesora Blocks is for people who know what their app should do but don't write code. You chat about what you need ("I run a small clinic and need to book patients into appointments"), approve a plain-English design, and get back a working FastAPI backend with passing tests, a Swagger page to try it and a project you can download.

```
"I run a small clinic. I need to book patients into appointments."
        │
        ▼
Requirements ──► Architect ──► [you approve the design] ──► Coder ⇄ Tester
        │
        ▼
Running API · tests passing · Swagger docs · downloadable project
```

![Mesora Blocks: a generated clinic API running, with a request sent from the Run view](docs/images/run.png)

---

## Features

- **Plain-language requirements.** The assistant asks one question at a time and finishes with a summary you confirm.
- **Design before code.** The proposed data, endpoints and access rules are shown in plain English. You approve them or ask for a change. Nothing is built before you approve.
- **Agents that check their own work.** The coder can't finish until its code passes checks in a sandbox. A separate tester writes tests from the design, not from the code, and sends failures back for a fix.
- **Safe by default.** Generated code is checked in a locked-down Docker container with no network access and strict limits.
- **A full workspace UI.** A code editor, file browser, module map, test results, search, a step-by-step activity log and a Run view to try every endpoint, in the browser or as a desktop app.
- **Works with several models.** Gemini, Claude through the API, or Claude Code with your own login.

---

## How it works

![How Mesora Blocks turns a description into a running API](docs/images/architecture.png)

Each agent is an LLM in a **ReAct loop** (Thought → Action → Observation). It asks for a tool call, the code runs the tool, and the result goes into the next step. The LLM never runs code itself.

| Agent | Job | Tools | Done when |
| --- | --- | --- | --- |
| **Requirements** | Understand what you want | Ask you a question | You confirm the summary |
| **Architect** | Turn requirements into a design (spec) | Validate the spec against a schema | You approve the design |
| **Coder** | Build the FastAPI app from the spec | Write, read and list files, run checks in the sandbox | The sandbox checks pass |
| **Tester** | Find where the app breaks the spec | Write tests, run them in the sandbox | All tests pass, or the fix limit is reached |

An **orchestrator** runs them in order and passes one shared project state between them:

1. Requirements chat until you confirm the summary.
2. The architect proposes a spec of entities, fields, endpoints, access rules and business rules. You approve it or request a change, which goes back to the architect.
3. The coder writes `app/` and calls the sandbox until everything passes. It can't edit the tests and can't finish while checks fail.
4. The tester runs two layers of tests:
   - **Contract tests, generated without an LLM:** auth (401/403), unknown ids (404) and invalid bodies (422).
   - **Behaviour tests, written by the LLM from the spec only:** happy paths and every business rule.
5. If the tester finds bugs, the coder gets one fix round. If that round fails, the last working code is restored and the known failures are shown to you.

Every step is logged with the agent, the action, the result, the tokens used and the time taken.

### The sandbox

With `SANDBOX=docker` (the default), checks run in a container with:

- no network (`--network none`)
- 512 MB of memory, 1 CPU and a 128-process limit
- a read-only root filesystem and a read-only mount of the workspace
- a 120-second timeout

`SANDBOX=local` runs checks as a plain subprocess, for machines without Docker. It offers **no isolation**.

---

## Quick start

Requires Python 3.12 and, for the sandbox, Docker.

```bash
git clone https://github.com/eugene-sew/mesorablocks.git
cd mesorablocks
python -m venv .venv
.venv/bin/pip install -r requirements.txt
cp .env.example .env          # then set LLM_PROVIDER and a key
docker build -t mesora-sandbox sandbox/
```

### Choose a model

Set these in `.env`:

| `LLM_PROVIDER` | Needs |
| --- | --- |
| `gemini` (default) | `GEMINI_API_KEY` |
| `claude` | `ANTHROPIC_API_KEY` |
| `claude-code` | A logged-in `claude` CLI. No key needed. `LLM_MODEL=sonnet`, `opus` or `haiku` |

`LLM_MODEL` and `LLM_FALLBACKS` (used when the main model is overloaded) are optional.

### Run it

```bash
.venv/bin/python -m ui                 # web UI at http://127.0.0.1:7860
.venv/bin/python -m ui.desktop         # the same UI in a native window
.venv/bin/python -m ui.make_app        # macOS: build an app for the Dock and Launchpad
.venv/bin/python run.py                # the whole flow in the terminal
.venv/bin/python run.py --serve <workspace>   # start an API that's already built
```

### Run the tests

```bash
.venv/bin/python -m pytest -q          # unit tests use a fake LLM; live tests skip without a key
.venv/bin/python -m pytest golden/clinic -q
```

---

## The workspace UI

<table>
<tr>
<td width="50%"><img src="docs/images/chat.png" alt="The requirements chat beside the generated code"><br><sub><b>Requirements chat.</b> The assistant asks one question at a time while the code appears beside it.</sub></td>
<td width="50%"><img src="docs/images/approve.png" alt="The design approval card with endpoints, access levels and rules"><br><sub><b>Design approval.</b> Endpoints, who can call them, and the business rules, in plain English.</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/images/tests.png" alt="The Tests view with every test passing"><br><sub><b>Tests.</b> Every test the tester ran, with its result.</sub></td>
<td width="50%"><img src="docs/images/map.png" alt="The Map view showing modules and routes"><br><sub><b>Map.</b> How the API's modules connect, and the routes each one serves.</sub></td>
</tr>
</table>

<sub>Screenshots show the clinic appointments example included in <code>golden/clinic</code>.</sub>

| View | Shows |
| --- | --- |
| **Home** | Code editor for the generated project |
| **Files** | The project's files |
| **Map** | How the API's modules import each other, and the routes each serves (read statically, never imported) |
| **Tests** | Every test, grouped by file, with the pass count |
| **Search** | Search inside the generated code |
| **Activity** | Every agent step, newest first |
| **Run** | Start the API and try every endpoint |
| **Settings** | Model and app settings |

**Download code** exports the whole project. Around the generated `app/`, Mesora Blocks writes a README, `requirements.txt`, a `Dockerfile` and ignore files from the spec, so the export is ready to run.

---

## Project structure

```
agents/      requirements, architect, coder, tester and the orchestrator
core/        LLM providers, spec schema, project state, tools, sandbox runner, scaffold, code map
sandbox/     Docker image and check script for running generated code
ui/          FastAPI server, static web UI and desktop wrapper
golden/      a hand-written reference project (clinic appointments) used to test each agent
tests/       unit and end-to-end tests
run.py       command-line runner
```

---

## Known limitations

- Generated APIs keep data in memory, so it's lost when the API restarts.
- Auth in generated APIs uses headers (`X-Role`, `X-User-Id`). It's for demonstration, not real authentication.
- One build runs at a time.

## Roadmap

- Persistent storage for generated APIs (SQLite per project)
- Publishing a built API to its own public URL
- A hosted version with sign-in and per-user limits
- Generating a frontend for the API

---

## Author

Built by **Eugene Sewor**: [eugened3v.cloud](https://eugened3v.cloud) · [LinkedIn](https://www.linkedin.com/in/eugene-sewor) · [GitHub](https://github.com/eugene-sew)
