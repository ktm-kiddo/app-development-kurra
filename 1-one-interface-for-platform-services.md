---
title: 1 · One interface for platform services
kuraa-document-id: 0thl04a8
---

Design one interface through which Kuraa's features ask for what the platform offers. Start with a design, not code.

Today each platform-specific thing is wired in its own way:

\- the desktop's ⌘N (\`Shell.onNewDocument\` in packages/client/src/shell.ts)

\- downloads through iOS's share sheet (docs/decisions/0300)

\- the platform's own spell checker

\- keys under iOS's data protection (0291)

The goal is one interface, offered to features through the feature runtime (0091). Features would ask what is available rather than which device they are on. Each platform (the Tauri desktop app, the iOS app, a plain browser, later Android) implements what it can.

Candidate services: share, open in another app, a file picker, haptics, native menus, system search (Spotlight), Shortcuts/App Intents, and the device's power and network state (another thread may design that last one; check docs/decisions and .claude/worktrees/ for it). This interface is the base for an optional iOS component later (native menus, share sheet, haptics, the Files app). Since third parties will write components, treat it as a published, versioned contract.

Read: 0006 and 0009 (shells and their boundary), 0127 (the Tauri shell), 0091, 0196 (components from elsewhere), packages/client/src/shell.ts, apps/tauri/, apps/ios/.

Deliver a decision record:

\- an inventory of what is wired ad hoc today

\- where the interface lives (shell, page, host)

\- how features discover and call it

\- how a service a platform lacks degrades

\- which services come first

\- options, with a recommendation

Then report to the owner and wait for their decision before writing code.

How to work here (CLAUDE.md and \~/.claude/CLAUDE.md say it in full): make a new worktree (EnterWorktree), then \`git reset --hard main\` (worktrees start from origin/main, and local main is ahead), then \`pnpm install\`. Run tests only through \~/.claude/bin/test-gate with run_in_background: true, and only to answer a real question. Never push; merge into local main only when the owner asks, through \~/.claude/bin/merge-to-main. Before numbering a decision record, check main and every worktree under .claude/worktrees/, because chats claim the same next number. The owner's standing rules: nothing special for phones (a change is for every device or none); keys and credentials are settings, never workspace data; prefer established libraries; backwards compatibility counts for little (no public users yet).
