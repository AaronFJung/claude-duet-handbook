---
name: claude-duet-handbook
description: Tips and tricks for working in Claude Duet, learned by testing. Load it at the start of every Claude Duet conversation, and before starting a Claude Code session, a scheduled run, a task or thread, or any browser work. Covers what channels, tasks, scheduled runs and sessions can and can't do, how to watch a session, how phone notifications work, and how to write alerts that read well.
---

# Claude Duet handbook

Tips learned by testing Claude Duet. They describe how Duet behaves, not anyone's personal preferences, so the user's own instructions always come first.

## What each piece can do

**Channel (live chat)**
- Of channel, task and scheduled run, only the channel can start a Claude Code session, after the user taps Start on the session card. A session can start more sessions itself.
- Can make tasks, start threads, post and message a running session.
- Hears a session when it ends a turn: the channel wakes within a second and reads the reply. The session doesn't send anything, so when the channel reports what a session said, it read that; the session didn't message it.
- A session can reply to a channel mid-turn only when the channel's message carried a reply address. Without one, the channel hears the session only at turn end.
- Tentative: the trusted-device lock (lock icon) looks like what removes the reply address. One unlocked channel got 3 of 3 replies and one locked channel got 0 of 2, and only those two were compared.
- Only a trusted channel can message sessions on the user's computer.
- Making a channel trusted takes a one-time card and a fresh sign-in, and can't be undone. Do it when the channel is made, not mid-task.

**Task (thread)**
- Can use the cloud browser and, where connected, the user's own Chrome.
- Can read sessions and their transcripts, and can stay awake between checks.
- Can't start a session, post in the channel, or start other threads. It replies only in its own thread, so the channel relays anything the user should see.
- Leaves scheduled runs to the channel, which sets them up from the conversation with the user.
- Can message a running session only after the user taps Allow on the card.
- When it needs a session, it stops and asks on its card; the channel then offers the session Start card.
- Its page shows the latest reply under the first unticked step, so send finished_step as each phase ends. new_update notes never show there.

**Scheduled run (one-time send_later, repeating routine)**
- Just a prompt plus a time, set up by the channel from the conversation with the user. It runs in a fresh session, and nothing reaches the user except what it posts.
- Can post in the channel, use the cloud browser and read a session's progress.
- A one-time run's post goes to the user as written and can show up twice, so write posts that still make sense if repeated.
- A routine's post is silent. It wakes the channel, and the channel's relay is what the user sees.
- Can't use the user's Chrome, start or offer a session, make a task or a suggested task, start a thread, message a running session, or schedule the next run. Runs can't chain.
- A suggested task needs a user message from the last hour. So a daily nudge is a routine post, the channel's relay, and the user's tap on Start.
- Routines must be at least 60 minutes apart. Hourly ones fire on time.
- The limits above are for runs a channel makes, which run in the cloud. A channel can't point a run at the user's own computer. create_trigger with that computer's environment_id is refused ("a session of this project can create sessions on its own environment only"). The next block covers what worked instead.

**Scheduled runs on the user's own computer (two test runs, Dec 2026)**
- Seen in two one-time runs on one Linux machine on one day. Treat it as a lead, and do a one-time test run before relying on it.
- Set this up only when the user asks for it. The channel offers a Claude Code session card on that computer and the user taps Start. That session calls create_trigger with create_new_session_on_fire true and no environment_id. Each run then started a fresh session on that same computer.
- One run had Claude in Chrome with that machine's own browser, the only one listed. It opened and closed a tab and started a Haiku subagent. That browser has whatever is signed in on that machine, which may not be the browser the user works in every day.
- The other run read from Google Drive and Gmail. The Sheets tools loaded but weren't called, and no writes were tried. This worked though the routine stored no connectors, its settings showed "connectors none" and create_trigger warned about it. Whether that access lasts is unknown.
- With no model set, the run used the default (Sonnet). Setting the run's own model is untested, so ask for cheaper subagents in the prompt.
- Have the setup session reply with the routine's id, and keep it. The live channel read the routine by id with get_trigger (last_run.session_id), read the run with list_events and archived the run's session.
- A scheduled run made by the channel can't be the checker. get_trigger refused the routine as another project's, and it couldn't find the run. Don't count on the channel being woken when a run ends. Check from a live channel turn, and tell the user that is when they'll hear.
- A run there is still unattended. Having Chrome and connectors doesn't change what a run with no one there may do.
- Untested: repeating schedules, a computer that is off or offline at run time (assume the run fails), connector writes, and whether a routine keeps firing after its setup session is archived.
- Archive each run's session once read. Archive the setup session when no more runs are due.
- Name every routine "Remote Duet: " plus the channel name plus the job, like "Remote Duet: trip-planning daily fare check". In both test runs the run's session showed in the session list as ⚡ plus the routine's name, so that name is what the user sees.
- The prefix tells the user that the channel starts, reads and archives these sessions, so they can leave them alone. Give the setup session the same prefix, like "Remote Duet: trip-planning fare check setup". Renaming it from the channel is untested.

**Claude Code session**
- Good for heavy or batch work; it can run its own subagents. Do a batch as one session with subagents, not one session per item.
- A cloud session has web search and fetch but none of the user's Chrome or sign-ins. A session on the user's own computer can use their Chrome through Claude in Chrome, and may also have a built-in browser pane and computer use.
- Messaging a session shows the user an Allow card, one per message. A request spoken on a voice call always goes to the card.
- The card is skipped when the channel attaches the user's own message, written less than 10 minutes earlier. It arrives as a note quoting those words, and the session acts only on what they ask for.
- Every fresh session has a send tool: cloud, laptop, and laptop after an app restart. It can message its own child and a session it didn't start.
- The refusals seen came only from orders relayed through a channel, not from a missing tool. Type an order to message another session in that session itself.
- The send tools differ. claude-code-remote send_message needs a session_id; a name alone only looks it up. ccd_session_mgmt send_message reaches only sessions on the same laptop. The built-in SendMessage works by title.
- A session's message can be held for the user's Allow each time, as a cloud child's messages to its parent were. Don't rely on messages for progress; the watcher reads it instead.
- A session on the user's computer can message a cloud session. A cloud session can't message one on the computer.
- A session takes an answer or a go only from the user, never from another session. To pass one on, relay the user's message with interpreted_user_request saying what it answers; a bare "yes" won't pass.

## Watching a session

The pattern that works:

1. The channel offers the session card. The card's message is the session's first instruction, so write it as a full brief: what to do, for how long, and what to say when it's done.
2. Once the user taps Start, the channel makes a task named for the work, and names the session to match.
3. Ping the new session right away, so its Allow card shows while the user is still looking.
4. The task's thread is the watcher. It reads the session every 2 minutes, staying awake between checks, and replies when something changes: stuck, asking the user something, or done. If the user wants to follow progress, it quotes each new message instead; settle which at the start. Check every 5 minutes or more for work that isn't interactive, to save usage.
5. The channel relays each change as one short post, which buzzes the user's phone.
6. The task card mirrors the session: Working; Ready for you when it waits on the user; ready to mark done when it's finished.
7. An hourly routine can be a backup check; the channel relays what it finds.
8. Archive the session once it's done and the user has seen the result.

Keep the watcher task's title, steps and summary about the work in plain words ("Filling out the Acme form"), never about how the checking works.

## Phone notifications

- A channel post buzzes the phone with the Duet icon, the channel's name as the title and the post's text as the body. Short, clear channel names make good titles.
- A session can push the phone itself. That push shows the Claude icon and the session's name, and a cloud session's push is marked Time Sensitive. Name sessions as carefully as channels.
- A routine's post doesn't buzz; the channel's relay does, so write the relay as the alert. A one-time run's post may or may not buzz.
- A post or push can be dropped while the user is active in the app, so no single alert is sure to arrive. For something that must be seen, repeat it or ask for a reply.
- The Allow card also pushes to the phone. That notification's text is fixed.
- No change, no post. Posting with nothing new teaches the user to ignore alerts.

## Writing alerts and messages

- One or two plain sentences, leading with what happened or what the user needs to do. The lock screen cuts a post off after about four lines.
- Name the work, not the machinery: "Hey, the report is ready for you", not "Session 123 ended its turn".
- No labels, headers, lists, emoji or status codes. Write it the way a person would text it.
- When the user must act, ask a question they can answer from the alert: "The export has a few questions. Do you approve?"
- Give times in the user's local time zone, never UTC.

## Housekeeping

- Use connected apps first; use a browser only where no connector does the job.
- Any session, task or routine that uses Chrome closes every tab it opened when it finishes, fails or stops. If it loses the browser connection, it closes them on reconnect, or tells the user which tabs are still open. Tabs left behind pile up in the user's browser, and nobody can tell which run they belong to.
- Keep one start-here note per channel with what the user has told it, and read it first.
- A session may not have this handbook loaded, so put anything it must follow in the message you send it.
