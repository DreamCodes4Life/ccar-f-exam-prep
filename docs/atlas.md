# Atlas

A map of this repo, kept up to date as it changes. The [README](../README.md) has the exam, the domains and the full list of steps.

## What it is

My working record while preparing for Anthropic's *Claude Certified Architect – Foundations* (CCAR-F) exam. It follows a 17-step learning path: notebooks and notes for each step, and one revision sheet per exam domain. It is a study repo, not an app: nothing runs as a service.

## Parts and how they fit together

| Part | What it holds |
|---|---|
| [`learning-path.md`](../learning-path.md) | Every lesson of the path, with its link, hours, planned dates and a checkbox |
| [`02-building-with-the-claude-api/`](../02-building-with-the-claude-api/) | Step 2, the one in progress: notebooks 01 to 11, in the order of the lessons, `mcp_docs_server/` (a small MCP server for notebooks 09 and 10) and `notes.md` |
| [`exam/`](../exam/) | One revision sheet per exam domain, built up from the steps |
| [`CLAUDE.md`](../CLAUDE.md) | How Claude Code should help here: study partner, sources, versions, cost and git rules |
| [`requirements.txt`](../requirements.txt) | The Python packages the notebooks need |

A lesson goes from the course to a notebook. The notebook's key ideas go to the step's `notes.md`, and what the exam asks about goes to the matching sheet in `exam/`. From lesson 2.1 to 2.10, the notebooks also have exercises: a task, a cell for your answer, a hint, a solution and a check cell. In notebooks 03 to 10 the exercises and their checks make no API calls; in 01 and 02 some of them do.

## How to run it

1. `python3 -m venv .venv && .venv/bin/pip install -r requirements.txt`
2. Put `ANTHROPIC_API_KEY=...` in a `.env` file (gitignored).
3. Open a notebook with the `.venv` kernel and run it from the top. The lessons' cells call the Claude API, which costs money; their outputs are saved, so you can also just read them.

## What changed last

- **2027-01-01** — Lesson 2.10, Claude Code: three exercises (a note in the wrong place, locks on the right doors, a shared file without a key), and two corrections from today's docs: terminal sessions now start in auto mode, and a hook is for what must run every time.
- **2027-01-01** — Lesson 2.9, MCP: three exercises (a bakery with a plug, an error that helps, who decides?) and four points from the exam guide in the Domain 2 sheet.
- **2026-12-31** — Lesson 2.8, the features of Claude: three exercises (a quote that nobody wrote, a clock in front of the cookbook, four letters answered overnight) and a short part on Message Batches. The notebook and two exam sheets now say what the exam guide really tests: batches yes, prompt caching only that it exists, images no.
- **2026-12-31** — Lesson 2.7, RAG and agentic search: three exercises.
- **2026-12-30** — Lessons 2.5 and 2.6, tool use and the tool loop: three exercises each.

## Presentations

None in this repo.

## Demos

None in this repo. The notebooks, with their saved outputs, are the closest thing.
