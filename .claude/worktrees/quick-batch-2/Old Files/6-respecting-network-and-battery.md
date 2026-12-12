---
title: "6. Respecting Network and Battery"
kuraa-document-id: rpq2r25n
icon: 🍏
---

Design one "how much may I spend now" signal and the policy that uses it, for every device. Start with a design, not code.

Platforms say when a connection is costly or constrained, and when power is short:

\- iOS: NWPathMonitor's isExpensive and isConstrained (Low Data Mode); ProcessInfo's isLowPowerModeEnabled and thermalState sadf bkme

\- desktops: whether the computer is on battery

Today Kuraa ignores all of these.

Start with an inventory of what Kuraa does in the background: dialling devices and *keeping* connections (Hyperswarm; 0327's reconnect work), syncing, search *indexing*, word counts, fetching tools and voices, and so on. Then design:

\- how the shell reports the signal to the host **and** the page

\- what each kind of work does under each state *italics* 

Another thread may be designing one interface for platform services (power and network state among them). Check docs/decisions and .claude/worktrees/ for its record first, and plan for the signal to come through that interface.

Read: 0327, 0263, 0324, 0221, packages/client/src/shell.ts, apps/tauri/, apps/ios/.

Deliver a decision record with the inventory, the signals each platform offers, the policy, options and a recommendation. Then report to the owner and wait for their decision before writing code.

How to work here (CLAUDE.md and \~/.claude/CLAUDE.md say it in full): make a new worktree (EnterWorktree), then \`git reset --hard main\` (worktrees start from origin/main, and local main is ahead), then \`pnpm install\`. Run tests only through \~/.claude/bin/test-gate with run_in_background: true, and only to answer a real question. Never push; merge into local main only when the owner asks, through \~/.claude/bin/merge-to-main. Before numbering a decision record, check main and every worktree under .claude/worktrees/, because chats claim the same next number. The owner's standing rules: nothing special for phones (a change is for every device or none); keys and credentials are settings, never workspace data; prefer established libraries; backwards compatibility counts for little (no public users yet).
