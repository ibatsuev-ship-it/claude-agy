# agy in Claude Code - a second opinion from Gemini Neon

A Claude Code skill that lets Claude ask the Antigravity CLI (`agy`, Gemini Neon) for a second
opinion on a plan, an architecture or a disputed conclusion - only when the user asks for it.

`agy` is called through the wrapper `bin/agy-ask`, never directly: without settings `agy -p`
edits files and runs commands with no prompt. The wrapper makes the call read-only with agy's
own permission rules (no writes, no commands, no MCP, no URL fetches, no reads outside the
project directory), hides secret-looking files (the rest of the project, `.git` and dependency
trees included, stays readable), keeps one conversation per
task flow (`new` / `resume`, with a per-conversation lock) and prints a summary before the
answer. How Claude uses it is in `SKILL.md`.

Inside Herdr every call also gets a sub-terminal that shows a person what
was asked (the prompt; a very long one is shown by its start and end), what agy is doing and what it answered; ending that terminal stops
the call. The terminal only watches the call, so nothing depends on it: `--no-herdr` or
`AGY_ASK_HERDR=0` turns it off.

Herdr picks a terminal's icon from the program that runs in it, and here that is Python (on
macOS the process is named `Python`). To get the Antigravity icon, add this to
`~/.config/herdr-app/programs.json` (merge by hand into an existing file; checked on macOS):

```json
{ "programs": { "antigravity": { "match": ["agy-ask"] } }, "interpreters": ["Python"] }
```

With `Python` listed as an interpreter Herdr looks at the script's name; ordinary Python scripts
keep the Python icon.

## Files

```
SKILL.md       how Claude calls the wrapper and reads its output
bin/agy-ask    the wrapper (Python, standard library only)
```

State is kept in `~/.cache/agy-ask/`: `threads/` (directory, model and hides of each
conversation), `locks/`, `runs/` (prompt, settings, events, answer and summary of each call).

## Requirements

- The Antigravity CLI `agy` in PATH, logged in (`agy` once, interactively).
- Python 3 (standard library only). Used on macOS; not tested elsewhere.

## Install

```bash
git clone https://github.com/ibatsuev-ship-it/claude-agy.git ~/.claude/skills/agy
mkdir -p ~/.claude/bin && ln -sf ~/.claude/skills/agy/bin/agy-ask ~/.claude/bin/agy-ask
```

To have Claude call it only on request, add to `~/.claude/CLAUDE.md`:

```
## agy (Gemini Neon)

Only when the user explicitly asks to consult Neon / Gemini / agy: use the `agy` skill (wrapper
`~/.claude/bin/agy-ask`, read-only). Never call `agy` directly and never on your own initiative.
```

## Check

```bash
mkdir -p /tmp/agy-check && echo 'print("hi")' > /tmp/agy-check/a.py
echo 'Read a.py and say in one sentence what it does.' > /tmp/agy-check.txt
~/.claude/bin/agy-ask new --title "agy-ask check" --dir /tmp/agy-check /tmp/agy-check.txt
```

Expected: `status: SUCCESS` and a one-sentence answer. Run files are kept in
`~/.cache/agy-ask/runs/` for 14 days.

## Know before use

- What you send goes to Google under the terms of your Antigravity plan; on a personal plan
  that can include use for model improvement. Decide what a question may expose and use
  `--hide` for the rest.
- Web search (`search_web`) cannot be denied by agy's rules; the wrapper lists the queries.
- The secret scan runs at the start of a call; see `SKILL.md` for its limits.
- Reads outside the project directory are denied by listing everything next to it and next to
  each of its parents. The list is built again on every call, new or resumed, and is long for a
  directory with very many neighbours (`settings.json` in the run directory shows it).
