---
title: "5. Large files on demand"
kuraa-document-id: yyljg1b3
---

Design how large files (PDFs, images, audio) can be fetched when first opened rather than all at sync time, for every device. Start with a design, not code.

Every device holds every space; the owner's rule, 0221 step 9. A phone has the least storage, and iOS kills apps that use a lot of memory. The idea is to keep the history whole but fetch a large file's contents only when it is first opened, as git's partial clone does.

Find out first what libgit2 supports. Kuraa carries its own build (0227, 0281), and libgit2 may not support partial clone. Also find out what the peers' protocol would need (0263: packs between devices). Check how merges and their verification (peers/gate.ts re-makes a server's merges) would cope with contents not yet fetched.

Weigh the options:

\- partial clone with fetch on demand

\- pointer files in the manner of Git LFS

\- a separate store for large contents d

\- doing nothing

For each, say what search, renders and offline use lose.

Also in scope: the host freeing its caches when the system warns that memory is low (iOS's memory warning; other platforms' equivalents).

Read: 0221, 0227, 0257, 0255, 0263, 0281, 0301 (large files added), 0327 (the host measured on an iPhone), 0121.

Deliver a decision record with what libgit2 can do, the options, a recommendation and a first step. Then report to the owner and wait for their decision before writing code.

How to work here (CLAUDE.md and \~/.claude/CLAUDE.md say it in full): make a new worktree (EnterWorktree), then \`git reset --hard main\` (worktrees start from origin/main, and local main is ahead), then \`pnpm install\`. Run tests only through \~/.claude/bin/test-gate with run_in_background: true, and only to answer a real question. Never push; merge into local main only when the owner asks, through \~/.claude/bin/merge-to-main. Before numbering a decision record, check main and every worktree under .claude/worktrees/, because chats claim the same next number. The owner's standing rules: nothing special for phones (a change is for every device or none); keys and credentials are settings, never workspace data; prefer established libraries; backwards compatibility counts for little (no public users yet).
