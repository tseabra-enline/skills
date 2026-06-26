---
name: handoff
description: Write a transient, plain-text handoff prompt to continue the current work in a fresh session. Manual invocation only.
disable-model-invocation: true
---

# Handoff

Wrap up the current work into a handoff: a continuation prompt the user will paste as the first message of a new, cleared session so it picks up this work in a fresh context window. It is the deliberate alternative to compaction: a clean break that carries forward only what the next session needs to act, not a re-summary of the transcript.

Optional focus or scope for this handoff: $ARGUMENTS

## How to write it

Write the handoff as instructions for tackling the next task, not as a report of what was done. Lead with the objective and the first action; keep status and history to the minimum the next session needs to start working.

## Output rules

- Emit the handoff as plain text inside a single fenced code block, so the user can select and copy it cleanly.
- The handoff text must be plain: no Markdown, no headings, no bold or italics, no decorative bullets, no em dashes. Just labelled lines. This plain-text rule applies only to the handoff you emit, not to this skill file.
- Write no files. The handoff is transient: it lives in the user's clipboard and the next session's first message.
- Pointers, not payloads: reference identifiers (file path:line or symbol, commands, branch, commit, PR, Linear or issue IDs). Never paste file contents or long logs.
- Be honest about state: separate done-and-verified from in-flight or assumed; if something was not actually verified, say so.
- Stay lean: the smallest set of high-signal lines that lets the next session start immediately.
- If the user passed text when invoking the skill, treat it as the focus or scope to carry forward.

## Handoff structure

Open with one line stating this is a handoff continuing prior work in a fresh session, then these labelled lines (drop any that are empty):

- Objective: the goal of the next session, in one or two sentences.
- Do this next: the concrete first action to take, as an instruction.
- Plan: the ordered steps to reach the objective.
- You need to know: only the prior decisions, constraints, and context required to execute.
- Already in place: one or two lines on what is done and verified, so it is not redone.
- Watch out for: dead ends or gotchas that would trip up the next session.
- Done when: the definition of done and how to verify it.
- Pointers: files, commands, branch, commit, PR, Linear or issue IDs. References only.

Close the handoff with this exact line: Start by restating the objective and your first action in one line to confirm, then proceed. Read anything referenced above yourself rather than asking me to re-paste it.

## After the code block

Outside the code block, print two short lines so the user can file this session away and start clean:

1. A ready-to-run /clear [name] command for the session being closed, with [name] filled in as a short descriptive title drawn from the work (for example /clear handoff-skill). This labels the outgoing conversation in the resume picker.
2. A reminder: run that /clear [name], then paste the handoff block as the first message of the fresh session.
