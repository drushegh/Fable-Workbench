# Fable Workbench — a guide to reliable, verified Fable dialogues

A small, self-contained technique for holding **multi-turn design conversations with Fable**
subagents inside Claude Code — where every turn is **provably served by Fable end-to-end**, not
silently swapped to another model. Drop it into any project. Follow it top to bottom and run the
smoke test; you're set up when the smoke test prints `PASS`.

It's deliberately a throwaway workspace (a `_fable/` folder, git-excluded). Nothing here is
committed; delete `_fable/` when you're done.

## Prerequisites

- **Claude Code** with access to the **Fable** model (`model: "fable"` on the Agent tool).
- **`jq`** on your PATH (Git Bash on Windows ships it; on macOS `brew install jq`; on Linux your
  package manager). The verification depends on it.
- A **bash** shell (Git Bash on Windows, or any Unix shell).

Throughout, `$PROJ` means your project's absolute root, e.g. `/c/Users/you/code/myproject` on
Windows Git Bash or `/home/you/code/myproject` on Unix. On Windows, the *absolute path you pass to
the subagent* should be the native form (e.g. `C:\Users\you\code\myproject\_fable\...`).

---

## Why this exists — two hard constraints (both learned from harness transcripts)

**1. Every Fable turn must be a FRESH spawn.** Spawn Fable via the Agent tool with
`model: "fable"`, `subagent_type: "general-purpose"`. Do **NOT** continue/resume an existing agent
(e.g. via SendMessage) to get a multi-turn dialogue — on resume the harness **drops the model
override and the resumed turns silently run on the default model, not Fable.** The completion
notification hands you an agent ID; treat it as radioactive — never resume it. Multi-turn continuity
is carried by a *file the fresh agent reads each time*, never by resuming.

**2. Never trust the model's self-report.** A reply can *open* with "I am Fable" and still have
swapped mid-generation — the opening line proves nothing about the rest. Ground truth is the
harness's **per-message transcript**, one JSONL file per subagent at:

```
~/.claude/projects/<project-slug>/<your-session-uuid>/subagents/agent-<id>.jsonl
```

Every `assistant` record carries the real `.message.model`. Verify with **`jq` on that structured
field**, and require it to be `claude-fable-5` on **every** assistant message. **Do NOT
`grep '"model":"..."'` over the file** — Fable conversations contain model-id strings in their
*content* (you'll be discussing models), so a grep check false-FAILs a clean turn as "mixed
models". The script below does it correctly.

> **Finding your session UUID:** it's the directory name in your own scratchpad path (Claude Code
> gives you a per-session temp directory). The verifier keys off that UUID — which is globally
> unique — so it locates the right transcript without needing to know the project slug, and is
> portable across projects as-is.

---

## Step 1 — create the folder and git-exclude it

```bash
cd "$PROJ"
mkdir -p _fable
grep -qxF '_fable/' .git/info/exclude 2>/dev/null || echo '_fable/' >> .git/info/exclude
git check-ignore _fable/ && echo "ignored ok"
```

Use `.git/info/exclude` (local-only), **not** `.gitignore` — the workbench is throwaway and
shouldn't be committed or alter tracked ignore rules.

## Step 2 — create `_fable/verify-turn.sh`

Write this file exactly as-is (it is project-agnostic — no edits needed). On Windows, save it with
**LF** line endings (a CRLF shebang breaks it under Git Bash).

````bash
#!/usr/bin/env bash
# verify-turn.sh — prove a Fable turn was served 100% by claude-fable-5, end to end.
#
# Usage: bash _fable/verify-turn.sh <your-session-uuid> <nonce> <response-file>
#   session-uuid : the dir name in YOUR scratchpad path (your own session).
#   nonce        : per-turn nonce placed in the spawn prompt + the response head line.
#   response-file: _fable/<topic>/turns/NNN-response.md
#
# Ground truth = the harness per-message transcript, NOT the model's self-report.
# CRITICAL: read the STRUCTURED .message.model field on assistant records via jq —
# never grep '"model":"..."' over the file. Fable conversations CONTAIN model-id
# strings in their content, so a grep check false-FAILs a clean turn as "mixed-models".
# Keying off the unique session-uuid means this works in any project with no hardcoded slug.
set -uo pipefail
SESSION="${1:?need session-uuid}"
NONCE="${2:?need nonce}"
RESP="${3:?need response-file}"

# session-uuid is unique across projects, so this glob resolves to the right session dir.
find_t() { grep -l -- "$NONCE" "$HOME"/.claude/projects/*/"$SESSION"/subagents/agent-*.jsonl 2>/dev/null | head -1; }
T="$(find_t)"; [ -n "$T" ] || { sleep 3; T="$(find_t)"; }   # retry once for the flush race
[ -n "$T" ] || { echo "FAIL: no transcript with nonce $NONCE under session $SESSION"; exit 1; }

# Structured model histogram over ASSISTANT messages only.
models="$(jq -r 'select(.type=="assistant") | .message.model // .model // "UNKNOWN"' "$T" 2>/dev/null | sort -u)"
n_asst="$(jq -r 'select(.type=="assistant") | .message.model // .model // "UNKNOWN"' "$T" 2>/dev/null | grep -c .)"
n_models="$(printf '%s\n' "$models" | grep -c .)"
echo "transcript : $(basename "$T")"
echo "assistant messages: $n_asst"
echo "distinct models    : $(printf '%s' "$models" | paste -sd, -)"
[ "$n_models" -eq 1 ]            || { echo "FAIL: $n_models distinct models across the turn (partial swap)"; exit 1; }
[ "$models" = "claude-fable-5" ] || { echo "FAIL: served by '$models', not claude-fable-5"; exit 1; }

# Response-file integrity.
[ -f "$RESP" ] || { echo "FAIL: response file missing: $RESP"; exit 1; }
head -1 "$RESP" | grep -q "NONCE:$NONCE" || { echo "FAIL: nonce absent from response head (stale/ignored file?)"; exit 1; }
tail -1 "$RESP" | grep -q 'END-OF-TURN'  || { echo "FAIL: end sentinel missing (truncated write?)"; exit 1; }

# Soft signals (warn, never fail).
grep -q 'conversation\.md' "$T" || echo "WARN: transcript shows no read of conversation.md (fine for turn 1)"
grep -q '"stop_reason":"max_tokens"' "$T" && echo "WARN: a message stopped on max_tokens (possible truncation)"

echo "PASS: turn served 100% by claude-fable-5 across $n_asst assistant message(s)"
````

Syntax-check it: `bash -n _fable/verify-turn.sh`.

## Step 3 — create `_fable/PROTOCOL.md`

Your crib sheet — re-read it after any context compaction. Write it exactly as-is:

````markdown
# `_fable/` — Fable workbench (throwaway)

A workspace for holding reliable, verified conversations with **Fable** agents. Nothing here is
committed (local git-exclude only). Delete `_fable/` when done.

## Two hard constraints
1. **Every Fable turn = a FRESH spawn** (`model:"fable"`, `general-purpose`). NEVER resume/
   SendMessage an agent — resume drops the model override and silently runs on the default model.
   Continuity comes from `conversation.md`, not resume.
2. **Never trust self-report.** Verify from `agent-<id>.jsonl`
   (`~/.claude/projects/<slug>/<session>/subagents/`). Every `assistant` record has the real
   `.message.model`. Extract with `jq` on the structured field — NOT grep over the file (content
   contains model-id strings and false-fails). `verify-turn.sh` does it right.

## Layout (one folder per topic — architecture, design, whatever)
```
_fable/
  PROTOCOL.md              # this file
  verify-turn.sh           # the it-was-really-Fable gate
  <topic>/
    conversation.md        # canonical history. The orchestrator writes it, ONLY after PASS.
    turns/NNN-response.md   # raw capture, written by the Fable agent itself
    verify.log             # one PASS/FAIL line per turn
    archive/               # rotated old turns (keep conversation.md lean)
```
**Single-writer rule:** the Fable agent writes only under `turns/`; the orchestrator owns
`conversation.md` and `verify.log`. **Promote (append to `conversation.md`) ONLY after a PASS.**
Promote-before-verify poisons canonical history with text you'd later ingest as Fable's — the
ordering IS the integrity model.

## Per-turn round-trip
1. **Stage** — append to `<topic>/conversation.md`:
   ```
   ---
   ## Turn N — ORCHESTRATOR (<date>)
   <your message>
   ```
   Pick a fresh 8-hex nonce; it goes in the spawn prompt only.
2. **Spawn** — a fresh Fable agent (`model:"fable"`, `general-purpose`) with this prompt (the
   "NOT a project task" clause is load-bearing — otherwise a project's mandatory startup routine
   can make the subagent run scripts and edit state files):

   > You are one turn in an ongoing design dialogue. This is NOT a project task: skip any project
   > startup/cold-start routine entirely, run no scripts, do not read or modify any project state
   > files, do not commit anything.
   > 1. Read `<ABSOLUTE-PATH>/_fable/<topic>/conversation.md` in full — a running summary plus
   >    recent turns. The last `ORCHESTRATOR` section is the new message to you. (Older turns:
   >    `archive/`, read on demand.)
   > 2. Respond as yourself, continuing coherently.
   > 3. Write your COMPLETE response with the Write tool to
   >    `<ABSOLUTE-PATH>/_fable/<topic>/turns/NNN-response.md`: first line EXACTLY
   >    `TURN:N NONCE:<nonce>`, then a blank line, then the response, then a final line EXACTLY
   >    `END-OF-TURN-N`.
   > 4. Your final assistant message must be the full response text, not a summary.

3. **Capture** — trust the file on disk, not the returned message.
4. **Verify** — `bash _fable/verify-turn.sh <session-uuid> <nonce> _fable/<topic>/turns/NNN-response.md`;
   append the verdict to `verify.log`.
5. **Promote** — on `PASS`, append to `conversation.md`:
   `## Turn N — FABLE  [verified fable-only, <date>]` then the body of the response file minus its
   first/last sentinel lines. On `FAIL`, rename the file to `NNN-response.REJECTED.md`, leave
   `conversation.md` untouched, and respawn with a NEW nonce.

## conversation.md shape (continuity without resume)
```markdown
# Fable dialogue — <topic>     STATUS: turn N, <date>
## Running summary (refreshed every ~5 turns)
- Decisions so far:
- Open threads:
- Rejected approaches (don't relitigate):
## Recent turns (full text, last ~6)
...
```
When the file gets large (~40 KB / ~15k tokens), either rewrite the running summary yourself to
absorb the older turns, or ask Fable to do it in the next staged prompt, then move those turns to
`archive/` after promotion. Keep the live file lean so each spawn's read stays cheap.

## Gotchas
- **Startup gravity:** a subagent that runs the project's cold-start routine will edit state files —
  the "not a project task" clause guards against it.
- **SendMessage temptation** → silently drops to the default model. Always a fresh spawn.
- **Promote-before-verify** → poisons history. PASS first, then promote.
- **Transcript flush race** — the verifier retries once; if it still can't find the transcript,
  wait a moment and re-run.
- **Final message ≠ file** — promote from the file on disk, never from the returned chat message.
````

## Step 4 — smoke test (do this before declaring done)

Prove the whole pipeline with one throwaway turn:

1. Stage:
   ```bash
   cd "$PROJ"
   mkdir -p _fable/smoketest/turns
   NONCE=$(openssl rand -hex 4 2>/dev/null || (head -c4 /dev/urandom | od -An -tx1 | tr -d ' \n'))
   echo "nonce=$NONCE"
   printf '# smoketest\n\n---\n## Turn 1 — ORCHESTRATOR\nIn 2-3 sentences, confirm you read this file and say one thing as yourself. Plumbing test only.\n' > _fable/smoketest/conversation.md
   ```
2. Spawn a **fresh Fable agent** (`model:"fable"`, `general-purpose`) with a prompt telling it:
   this is NOT a project task (skip any startup routine, don't touch state files); read the
   absolute path to `_fable/smoketest/conversation.md`; respond as itself; write the full reply
   with the Write tool to `_fable/smoketest/turns/001-response.md` as first line EXACTLY
   `TURN:1 NONCE:<that nonce>`, blank line, the response, last line EXACTLY `END-OF-TURN-1`.
3. Verify (session UUID = the dir name in your scratchpad path):
   ```bash
   bash _fable/verify-turn.sh <YOUR-SESSION-UUID> <NONCE> _fable/smoketest/turns/001-response.md
   ```
   Expect `PASS: turn served 100% by claude-fable-5 ...`. If it FAILs, read the reason, fix, and
   re-run (never promote a failed turn). Then `rm -rf _fable/smoketest`.

## Done criteria

You're set up when `_fable/PROTOCOL.md` and `_fable/verify-turn.sh` exist, `_fable/` is
git-excluded, and the smoke test printed `PASS`. From then on, every real Fable conversation follows
the per-turn round-trip in `PROTOCOL.md`, and you only ever act on a Fable answer the verifier
passed.

---

*This technique is model-agnostic in spirit: the same fresh-spawn + transcript-verify pattern proves
any subagent ran on the model you intended. It matters most for Fable because resume silently
downgrades it — so the proof is the point.*
