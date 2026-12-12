---
title: "2. Waking the Phone when there’s news"
kuraa-document-id: one9s3br
---

# Here’s a layer to add in

Design how a phone learns a workspace changed while Kuraa is in the background. Start with a design, not code.

Today a phone syncs only while open, plus iOS's occasional background refresh (docs/decisions/0327). So it is often behind when opened. The likely fix is a silent push notification: something sends one when a workspace changes, and the phone wakes for about 30 seconds and fetches.

The key question to settle first: Apple delivers pushes only from a provider holding the app team's APNs key, but Kuraa's servers are run by their users (0099, 0170). So either Kuraa runs a small relay, or self-hosted servers can't push to the App Store app. Find out what Apple allows (current APNs and App Review rules). Weigh the options: a relay run by Kuraa, no push, or anything else that works. Count the privacy cost of each: a push should carry nothing about the workspace.

Also say how a device registers to be woken, who sends the push (a server, or any device that is online), and whether the same "wake me when there's news" applies to laptops that sleep. It should, if it can.

Read: 0221 (steps 8 and 9), 0327, 0263 (how a phone syncs), 0099 and 0170 (servers), 0174 (keys a server holds), 0291 and 0308 (the iOS app and TestFlight).

Deliver a decision record with options and a recommendation, then report to the owner and wait for their decision before writing code.

How to work here (CLAUDE.md and \~/.claude/CLAUDE.md say it in full): make a new worktree (EnterWorktree), then \`git reset --hard main\` (worktrees start from origin/main, and local main is ahead), then \`pnpm install\`. Run tests only through \~/.claude/bin/test-gate with run_in_background: true, and only to answer a real question. Never push; merge into local main only when the owner asks, through \~/.claude/bin/merge-to-main. Before numbering a decision record, check main and every worktree under .claude/worktrees/, because chats claim the same next number. The owner's standing rules: nothing special for phones (a change is for every device or none); keys and credentials are settings, never workspace data; prefer established libraries; backwards compatibility counts for little (no public users yet).
