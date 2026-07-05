# Fable Workbench

A small, self-contained technique for holding **multi-turn design conversations with Fable**
subagents inside [Claude Code](https://claude.com/claude-code) — where **every turn is provably
served by Fable end-to-end**, not silently swapped to another model.

👉 **The whole thing is one file: [`FABLE-WORKBENCH-GUIDE.md`](FABLE-WORKBENCH-GUIDE.md).** Follow it
top to bottom, run the smoke test, and you're set up when it prints `PASS`.

## The problem it solves

Fable is a great design partner, but two things quietly undermine using it across many turns:

1. **Resuming a subagent silently downgrades it.** If you continue an existing agent (e.g. via
   SendMessage) to get a multi-turn dialogue, the harness drops the `model: "fable"` override and
   the resumed turns run on the default model — with no warning.
2. **A model's self-report proves nothing.** A reply can open with "I am Fable" and still have
   swapped mid-generation.

The workbench fixes both with a simple discipline: **every turn is a fresh spawn**, continuity is
carried by a file the fresh agent re-reads each time, and **every turn is verified against the
harness's own per-message transcript** (`.message.model` must be `claude-fable-5` on *every*
assistant message) before it's trusted. A ~40-line `verify-turn.sh` does the check correctly (it
reads the structured JSON field with `jq` — a naive `grep` false-fails because Fable conversations
contain model-id strings in their content).

## What's in the guide

- The **two hard constraints** and why they exist.
- A 4-step setup: a git-excluded `_fable/` folder, the `verify-turn.sh` gate, and a `PROTOCOL.md`
  crib sheet.
- The **per-turn round-trip**: stage → spawn → capture → verify → promote (promote to canonical
  history *only after* a PASS — the ordering is the integrity model).
- A **smoke test** to prove the whole pipeline before you rely on it.
- Continuity-without-resume: how to keep a lean `conversation.md` across many turns (summary +
  archive rotation), one folder per topic.

## Requirements

- **Claude Code** with access to the **Fable** model.
- **`jq`** on your PATH (Git Bash on Windows ships it; `brew install jq` on macOS).
- A **bash** shell (Git Bash on Windows, or any Unix shell).

## How it works (one paragraph)

You keep a `conversation.md` per topic. Each turn you append your message, spawn a *fresh* Fable
agent that reads the file and writes its full reply to `turns/NNN-response.md` (bracketed by a
nonce header and an end sentinel), then run `verify-turn.sh` — which finds that turn's transcript by
its unique nonce, confirms every assistant message was `claude-fable-5`, and checks the response
file's integrity. Only on `PASS` do you append the reply to `conversation.md`. The result is a
design dialogue you can trust was Fable's, top to bottom.

---

*Share freely.* The pattern is model-agnostic in spirit — the same fresh-spawn + transcript-verify
approach proves any subagent ran on the model you intended — but it matters most for Fable, because
resume silently downgrades it, so the proof is the point.
