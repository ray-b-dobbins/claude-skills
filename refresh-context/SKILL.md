---
name: refresh-context
description: Use when the user wants to manually manage context across sessions — phrases like "refresh context", "refresh", "reset context", "summarize and clear", "context refresh" (write a handoff before /clear), or "read context refresh", "load context refresh", "resume from refresh", "continue from refresh" (load a prior handoff in a fresh chat). User-controlled alternative to auto-compaction. Always invoke when the user says "refresh" or "read/load context" in a context that plausibly means context management, even if they don't say the full phrase.
---

# Refresh Context

A user-controlled alternative to auto-compaction. The skill has two modes — **write** (summarize current state to a file) and **read** (load a prior summary in a fresh session).

## Pick a mode

- **Write mode** — phrases like "refresh context", "context refresh", "summarize and clear", or just "refresh" in a context-management context. → Go to *Write mode* below.
- **Read mode** — phrases like "read context refresh", "load context refresh", "resume from refresh", "load the refresh", or "continue from refresh". → Go to *Read mode* below.

If the phrase is ambiguous (e.g., the user just says "refresh" at the start of a fresh-feeling chat), ask one short clarifying question before acting.

## Why this exists

Long conversations hit diminishing returns. The model loses track of early decisions, prompt cache misses get expensive, and auto-compaction can drop nuance the user cared about preserving. Manual refresh lets the user decide *what* survives the reset and *how* it's framed for the next session.

## Write mode

### What to produce

Two artifacts in a single turn:

1. **A markdown file** at `<cwd>/.claude/context-refresh.md`. Create the `.claude` directory if it doesn't exist. Overwrite any prior refresh — this is a working file, not an append-only log.
2. **The same content printed inline** as a fenced ```` ```markdown ```` block, so the user can copy it without opening the file.

Then end the response with the closing instruction (see below). Don't add a trailing summary of what you just did — the artifact *is* the output.

### Summary structure

Use this template. Skip a section only if it has nothing real to report — don't pad with filler.

```markdown
# Context Refresh — <project name or cwd basename>
*Generated: <YYYY-MM-DD> — <branch if known, else cwd>*

## Where we are
<1–3 sentences framing the current goal and why it matters. Lead with what we're trying to accomplish, not the chronology of how we got here.>

## Decisions made (and why)
- **<decision>** — <reasoning, including any tradeoff considered or alternative rejected>
- ...

## Files touched this session
- `<path>` — <what changed, in one line>
- ...

(If nothing was modified, write: "No files modified — research/planning only.")

## Open questions / unresolved
- <Question the user hasn't answered, blocker, or thing we deferred>
- ...

## Immediate next step
<One concrete action. Not a list — pick the single next thing to do.>

## Watch out for
- <Fragile or non-obvious state a fresh session would miss: half-applied edit, failing test, flag that needs flipping, background process running, in-flight migration, etc.>
- ...

## How to resume
After `/clear`, do any one of these:
> Read context refresh
> @.claude/context-refresh.md continue from here
> Read .claude/context-refresh.md and continue from there
```

### Quality bar

A good refresh lets a Claude with zero prior context pick up exactly where the session left off. Mentally test it: if your memory were wiped and you read this, would you know what to do next?

- **Be specific.** "Working on auth" is useless. "Implementing JWT refresh-token rotation in `src/auth/refresh.ts`; rotation logic written but the concurrent-refresh test is red" is useful. Include file paths, function names, line numbers where relevant.
- **Capture the why, not just the what.** "Switched from cookies to localStorage *because the mobile webview doesn't share cookies with the native app*" — the reason is what stops the next session from undoing the decision.
- **Don't quote file contents verbatim.** Reference paths and line numbers. The fresh session can re-read.
- **Skip what auto-memory already persists.** The user's identity, durable preferences, and project background carry across sessions via `MEMORY.md`. Don't restate them — focus on *this session's* working state.
- **Flag mid-flight work loudly.** Uncommitted edits, half-applied refactors, processes running in the background, tests left red — these all belong in "Watch out for" so the next session doesn't trip over them.
- **Stay lean.** A refresh that reproduces the bloat defeats the point. If a section runs more than ~6 bullets, you're probably including things that don't matter.

### Edge cases

**Conversation just started / nothing substantive to summarize.** Say so plainly. Don't fabricate a summary to fill the template. Suggest the user keep working and refresh later. Example response: "We've barely started — there's nothing meaningful to preserve yet. Keep going and refresh once we've made some real progress."

**Multiple unrelated threads in one session.** Summarize the most recent active thread in full. Mention the other threads in one line under "Watch out for" so they're not forgotten (e.g., "Earlier in session we also discussed X — not captured here, ask if you want to resume that").

**User invokes refresh mid-tool-call or mid-edit.** Finish or safely abort the in-flight action first, then summarize. Note any partial state in "Watch out for" — e.g., "Edit to `foo.ts` was applied but tests not yet rerun".

**Ambiguous "refresh" phrasing.** If the user says just "refresh" in a context where they plausibly mean something else ("refresh the page", "refresh my memory on X"), do a one-line check before generating: "You want a context-refresh summary so you can /clear, right?"

### Closing instruction

After producing the file and the fenced block, end your response with exactly this line (substituting the actual path):

> Saved to `.claude/context-refresh.md`. Run `/clear`, then say **"Read context refresh"** (or paste the block above).

## Read mode

Triggered by phrases like "read context refresh", "load context refresh", "resume from refresh", "continue from refresh".

What to do, in order:

1. **Read the file** at `<cwd>/.claude/context-refresh.md` using the Read tool.
2. **If the file is missing**, say so plainly and ask if the user meant a different path or if they forgot to write a refresh in the prior session. Don't fabricate a summary.
3. **If the file exists**, briefly acknowledge what you've loaded (1–2 sentences naming the project and current task), then state the **Immediate next step** verbatim from the file as your proposed action. Don't dump the whole file back at the user — they wrote it, they don't need to re-read it.
4. **Surface the "Watch out for" items** before doing any work, so the user can confirm or redirect. Fragile state caught early prevents redoing work.
5. **Wait for confirmation** before taking any irreversible action (commits, pushes, destructive edits). The prior session's "Immediate next step" is a strong signal but not a standing authorization — context may have shifted.

Then proceed with the work.

### Read-mode quality bar

- Don't re-summarize what's in the file — the user already decided what to preserve.
- Don't restart the prior session's reasoning from scratch — trust the **Decisions made (and why)** section.
- Do call out anything in the file that's now stale or contradicted by the current cwd state (e.g., a "files touched" entry that no longer exists, a branch that's been deleted).
