---
title: "4. Components and App Store"
kuraa-document-id: b59q36m5
---

Settle how components from elsewhere work in the iOS app, and design loading them in a way not tied to Node. Start with a design, not code.

The owner's goal is that every kind of component can be added by third parties, with their contracts as published interfaces. But App Store Review Guideline 2.5.2 forbids downloading code that changes what an app does, and docs/decisions/0221 lists "how App Review treats components' page halves" as undecided. Separately, the host gives components' host halves the shared modules through Node's \`module.register\` hook, which Bare (the phone's runtime) lacks (0323).

A Bare investigation runs in another thread and may already have proposed a way to load components. Check docs/decisions and .claude/worktrees/ for its record first, and build on it or coordinate rather than duplicate.

Read the current text of guideline 2.5.2 and any related rules first. Then classify the kinds of component by what they carry:

\- data only (themes, language packs)

\- page code

\- host code

\- native code or programs

For each kind, say what iOS allows: download, bundle with the app, or run on another device (a server or a computer of the person's).

Read: 0196 (components from elsewhere), 0020, 0083, 0084, 0146, 0189, 0321, 0323, 0221.

Deliver a decision record with the classification, the rules quoted with their sources, a loading design that works under both Node and Bare, options and a recommendation. Then report to the owner and wait for their decision before writing code.

How to work here (CLAUDE.md and \~/.claude/CLAUDE.md say it in full): make a new worktree (EnterWorktree), then \`git reset --hard main\` (worktrees start from origin/main, and local main is ahead), then \`pnpm install\`. Run tests only through \~/.claude/bin/test-gate with run_in_background: true, and only to answer a real question. Never push; merge into local main only when the owner asks, through \~/.claude/bin/merge-to-main. Before numbering a decision record, check main and every worktree under .claude/worktrees/, because chats claim the same next number. The owner's standing rules: nothing special for phones (a change is for every device or none); keys and credentials are settings, never workspace data; prefer established libraries; backwards compatibility counts for little (no public users yet).
