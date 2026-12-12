---
name: agy
description: Ask Gemini Neon (Antigravity CLI `agy`) for a second opinion through the read-only wrapper ~/.claude/bin/agy-ask - a plan, an architecture, a design choice, an audit plan, a disputed conclusion. Use ONLY when the user explicitly asks - "/agy", "спроси neon", "сверься с neon", "обсуди с neon", "что думает neon/gemini", "спроси agy", "ask neon", "ask gemini". Never call agy on your own initiative and never instead of the codex review.
---

# agy - a second opinion from Gemini Neon

Claude Code stays the main environment; Neon is consulted when the user asks. Neon is good at
plans, architecture and "what is missing" questions; codex stays the reviewer of diffs. Neon's
answer is an opinion: check its claims against the code before acting on them, and tell the user
where you agree and where you do not - do not apply its suggestions silently.

## Call

Write the prompt to a file in the scratchpad, then:

```
~/.claude/bin/agy-ask new --title "<what is asked>" --dir <project dir> <prompt file>
~/.claude/bin/agy-ask resume <conversation_id> --title "..." --dir <same dir> <prompt file>
```

- `--title` on every call, new and resume: 3-8 words a person understands without context - the
  task and the round ("Billing split plan - critique, round 2"), in the language you use with
  the user. It names the Herdr sub-terminal and heads its screen; without it the prompt's first
  line is used.

- `--dir` - agy runs there and may **read** the project (files, search). It cannot write, edit,
  run commands, use MCP or fetch URLs, and cannot read outside `--dir` (symlinks included): agy's
  own permission rules enforce it (`--settings`, verified live on agy 1.5.25; reads inside
  and denials outside `--dir` again on 1.5.29). The home directory and its parents are refused.
  `--dir` may be under `/tmp` or another linked path (a scratchpad copy of a project): the
  wrapper works with the real path.
- Hidden automatically (the summary lists them, all rules are in `out_dir/settings.json`):
  only secret files in `--dir` (`.env*`, keys, `*.pem`, `credentials*`, `*.tfvars`, `.secrets/`,
  ...; names case-insensitive, symlink targets and hard links too). Everything else is readable,
  `.git/` and dependency trees (`node_modules`, `.venv`, ...) included - the user wants Neon to
  see the whole code base (2026-12-12); inside those trees secret-looking names are not hidden,
  except a `.git/config` that carries credentials. Neon cannot run `git`: when it asks for
  history, a diff or a command's output, get it yourself and send it with `resume` (user
  decision 2026-12-12). (agy asks before reading `.git`, so the wrapper
  adds an allow rule for each `.git` directory; live-checked on 1.5.29.) `--hide PATH` (repeatable) hides
  more, e.g. raw data dumps the question does not need (`--hide raw_dumps`); hides are
  remembered for the thread. The scan runs at the start of each call: a secret file created
  during the call is not hidden, and neither is a hard link to a file inside a hidden directory
  or to a `--hide` file.
- `--model` - new threads only; default `gemini-4-neon-high`. `gemini-4-neon-xhigh` only when the
  user asks; `agy models` lists the rest. A resumed thread keeps its model, directory and hides;
  only threads started by `agy-ask` (after their first call has ended) can be resumed.
- `--timeout SEC` (default 1200) - then the wrapper stops agy (`status: TIMEOUT`, exit 124).
- `--out DIR` - parent for the run directory; must be outside `--dir`.
- One thread per task flow, as with codex: rounds of one discussion go to `resume`.
- The Bash tool stops a foreground command after 10 minutes. For big questions (xhigh, many
  files) run with `run_in_background: true`, redirect stdout to a file, read it when notified.

## Inside Herdr

When `HC_TERMINAL_SOCKET` is set, the wrapper opens a Herdr sub-terminal under this session and
prints `herdr: this call is shown in terminal tN` after `out_dir`. The user sees there who
asked, the thread, the model, the prompt (over 150 screen lines: its start and end), every file
agy reads, its messages, a live "doing now" line and the result - so write the prompt so that a
person can follow it. The terminal only watches the call: agy is still run by the wrapper, and
the summary, answer and exit codes are the same. Ending the terminal (`hc kill tN`, the
sidebar) while the call runs tells the wrapper to stop it: exit 143 and `error: interrupted by
signal 15`, normally with `status: ERROR (interrupted)`; if agy had already finished, the
status and the answer are the finished ones; if agy had not started yet, `status: NO RESULT`
and `nothing ran`. Ending it after the summary is written changes nothing. Do not `hc kill` or `hc rm` these terminals unless the
user asks. `--no-herdr` (or `AGY_ASK_HERDR=0`) turns the terminal off; `warning: no Herdr
terminal for this call` means it could not be opened and the call ran unseen.

## Prompt

- Self-contained: Neon does not see this conversation. State the goal, the context, the
  constraints and what you want back (critique, risks, alternatives, a verdict).
- Point at files by path instead of pasting them - Neon reads `--dir` itself. The prompt goes in
  argv and is limited to 120 KB.
- Ask for a concise answer, with file:line for claims about code.
- The wrapper prepends a short note on new threads telling Neon it is consulted read-only.
- The user knows the Google terms for agy (personal plan) and decides what to send; do not
  re-ask about it.

## Output

`out_dir:` first, then the summary, then `--- answer ---`. Read the summary before trusting the
answer:

- `conversation_id` - for `resume`; `UNKNOWN` means agy did not start a conversation.
- `status: SUCCESS` - anything else (`ERROR (...)`, `TIMEOUT`, `NO RESULT`, `EMPTY ANSWER`,
  `STOPPED AT A PERMISSION PROMPT`) means the answer is missing or incomplete; `stderr:` and
  `error:` lines say why. A permission prompt cuts the whole turn off in headless mode; the
  wrapper denies everything outside `--dir` up front to avoid that, so if it still happens,
  `resume` with "you cannot read X, answer without it".
- `denied by policy` - Neon tried something the policy refuses (a write, a command, a hidden
  file). Usually harmless; if the answer depends on it, give Neon what it needs in the prompt.
  `tool errors` - ordinary failures (missing file and the like).
- `web searches` - agy's `search_web` cannot be denied by its rules; the queries are listed here.
- `BUSY` (exit 75) - another call is using the conversation; wait for it (check your own
  background tasks first). If the wrapper itself was killed, its agy keeps the lock until it
  ends (at the latest `--timeout` + 120 s).

Exit codes: 0 ok, 1 agy failed or no result, 2 usage error, 75 BUSY, 124 timed out,
128+N interrupted by a signal. Full events, stderr, prompt, settings and answer are in `out_dir`
(`~/.cache/agy-ask/runs/`, pruned after 14 days).

## When something is off

| Symptom | Do |
|---|---|
| `agy not found in PATH` | The Antigravity CLI is not installed or not on PATH; ask the user. |
| auth / login errors in `stderr:` | Ask the user to run `! agy` once and log in. |
| quota / rate limit | `agy usage` shows the limits; wait for the reset, do not hammer. |
| `invalid model selection` | `agy models` lists valid slugs. |
| `thread ... was started in X, not Y` | Resume with the original `--dir`, or start a new thread. |
| `no agy-ask record for conversation` | Unknown id, a thread still in its first call, or one made outside the wrapper: start a new thread. |

## Files

- Wrapper: `~/.claude/skills/agy/bin/agy-ask` (stdlib Python); `~/.claude/bin/agy-ask` is a
  symlink to it.
- Source: https://github.com/ibatsuev-ship-it/claude-agy (this file, the wrapper, a README). If
  the installed skill is a plain copy and not a clone, carry changes over to the repository.
- State: `~/.cache/agy-ask/` - `threads/<id>.json` (dir, model, calls), `locks/`, `runs/`.
- The Herdr terminal runs `agy-ask __view <out_dir>` (class `Screen`): it reads `view.json`,
  `prompt.md`, `events.jsonl`, then `summary.txt` and `answer.md`. It knows the call is alive by
  the lock the wrapper holds on `call.lock` in `out_dir`, and signals the wrapper's pid only
  then, only before `summary.txt` exists and only if `view.on` is there - the wrapper writes it
  when Herdr confirmed the launch. `view.off` means the launch was not confirmed: such a
  terminal exits when it sees the file and cannot stop the call. It reports no agent status
  (OSC 7501) on purpose: that would make each call an agent of its own in Herdr. Its icon in
  the sidebar comes from `~/.config/herdr-app/programs.json` (README, "Inside Herdr" part).
- Without settings, `agy -p` runs in `auto` mode and edits files and runs commands with no
  prompt; `--sandbox` and `--mode plan` do not prevent writes. Never call `agy` directly for a
  consultation - always through the wrapper.
