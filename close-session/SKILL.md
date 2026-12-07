---
name: close-session
description: Cleans up what this session created, then ends it by closing its Rex tab.
disable-model-invocation: true
---

# Close session

- Remove only what this session created: worktrees, branches, temporary files, subagents, processes
  and Rex tabs. Leave everything else as it is.
- To find it all, go back through every command and agent this session started, reading the
  transcript file if earlier turns were summarized. Then check for live child processes of this
  Claude process. Neither is enough alone: daemons, containers and VMs detach from the process tree.
- Delete a branch or worktree only when nothing is uncommitted and all its work is on the default
  branch, however it landed. Commit hashes change on squash or rebase, so fetch and compare content:
  the work has landed if the first line of `git merge-tree --write-tree origin/main HEAD` equals
  `git rev-parse 'origin/main^{tree}'`.
- If everything is clean, close the tab without a report. If anything is left over or unclear, stop,
  say what it is and ask.
- Close the tab last, in a call of its own. If it holds other panes, close only this one.
