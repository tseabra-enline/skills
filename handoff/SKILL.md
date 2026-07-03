---
name: handoff
description: Write a transient, plain-text handoff prompt to continue the current work in a fresh session. Manual invocation only.
disable-model-invocation: true
---

# Handoff

Wrap up the current work into a handoff: a continuation prompt the user will paste
as the first message of a new, cleared session so it picks up this work in a fresh
context window. It is the deliberate alternative to compaction: a clean break that
carries forward only what the next session needs to act, not a re-summary of the
transcript.

Optional focus or scope for this handoff: $ARGUMENTS

## How to write it

Write the handoff as instructions for tackling the next task, not as a report of
what was done. Lead with the objective and the first action; keep status and
history to the minimum the next session needs to start working.

## Output rules

- Emit the handoff as plain text inside a single fenced code block. Emit nothing
  before the code block, and nothing after it except the single line described in
  "After the code block".
- The handoff text must be plain: no Markdown, no headings, no bold or italics,
  no decorative bullets, no em dashes. Just labelled lines. This plain-text rule
  applies only to the handoff you emit, not to this skill file.
- Write no files. The handoff is transient: it lives in the user's clipboard and
  the next session's first message.
- Pointers, not payloads: reference identifiers (file path:line or symbol,
  commands, branch, commit, PR, Linear or issue IDs). Never paste file contents
  or long logs.
- Be honest about state: separate done-and-verified from in-flight or assumed;
  if something was not actually verified, say so.
- Stay lean: the smallest set of high-signal lines that lets the next session
  start immediately.
- If the user passed text when invoking the skill, treat it as the focus or scope
  to carry forward.

## Handoff structure

Inside the code block, in this order:

- First line of the block, exactly: `===== HANDOFF START =====`
- Then these labelled lines (drop any that are empty):
  - Objective: the goal of the next session, in one or two sentences.
  - Do this next: the concrete first action to take, as an instruction.
  - Plan: the ordered steps to reach the objective.
  - You need to know: only the prior decisions, constraints, and context required
    to execute.
  - Already in place: one or two lines on what is done and verified, so it is not
    redone.
  - Watch out for: dead ends or gotchas that would trip up the next session.
  - Done when: the definition of done and how to verify it.
  - Pointers: files, commands, branch, commit, PR, Linear or issue IDs.
    References only.
- Then this exact line: Start by restating the objective and your first action in one line to confirm, then proceed. Read anything referenced above yourself rather than asking me to re-paste it.
- Last line of the block, exactly: `===== HANDOFF END =====`

The two guard lines are just visual markers for where to start and stop selecting
when copying. Do not add any other framing or instructions.

## After the code block

Leave a blank line after the closing code block, then print only one bare line:
a ready-to-run `/rename [name]` command. This renames the session you are
closing now so it is findable later; it does not name the new session that will
receive the handoff. Draw `[name]` from what this closing session actually
worked on across the whole conversation, capturing its overall arc, not from the
next task's focus or the `$ARGUMENTS` scope, which is usually narrower or purely
forward-looking. For example, a session that audited a library and then settled
several decisions might be `/rename library-audit-and-decisions`, not the name
of the one follow-up task it handed off. No reminders, no other prose.
