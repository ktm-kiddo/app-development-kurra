---
title: "3. Sending work to a device that can do it"
kuraa-document-id: 1mf504hj
---

Design how Kuraa sends work to a device that can do it, in place of branches on what kind of device this is. Start with a design, not code. Here is some text

Some work already goes elsewhere: on a phone, renders go to WebKit's WebAssembly (docs/decisions/0300); running code (R in Podman) is meant to go to a server for a device without Podman (0221 step 9). Generalised, each device says what it can do (run code in Podman, render with pandoc or Typst, and so on), and work goes to a capable device among the workspace's devices. That covers a phone, and equally a laptop without Podman.

Start with an inventory: search the host, the peers and the components for places that branch on the platform or on a tool being present. Then design:

\- how devices announce what they can do over the peers

\- how one is chosen

\- who may run work for whom (trust and permissions)

\- what happens when no capable device is online

\- how results come back

Read: 0011 and 0013 (running chunks and sandboxing), 0092 (running code is a component), 0107 (rendering without Podman), 0300, 0322 (a run's controls), 0221 (step 9), 0110, 0263.

Deliver a decision record with the inventory, options, a recommendation and a first step. Then report to the owner and wait for their decision before writing code.

How to work here (CLAUDE.md and \~/.claude/CLAUDE.md say it in full): make a new worktree (EnterWorktree), then \`git reset --hard main\` (worktrees start from origin/main, and local main is ahead), then \`pnpm install\`. Run tests only through \~/.claude/bin/test-gate with run_in_background: true, and only to answer a real question. Never push; merge into local main only when the owner asks, through \~/.claude/bin/merge-to-main. Before numbering a decision record, check main and every worktree under .claude/worktrees/, because chats claim the same next number. The owner's standing rules: nothing special for phones (a change is for every device or none); keys and credentials are settings, never workspace data; prefer established libraries; backwards compatibility counts for little (no public users yet).
