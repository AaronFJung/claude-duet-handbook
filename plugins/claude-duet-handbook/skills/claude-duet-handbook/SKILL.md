---
name: claude-duet-handbook
description: Tips and tricks for working in Claude Duet, learned by testing. Load it at the start of every Claude Duet conversation, and before starting a Claude Code session, a scheduled run, a task or thread, or any browser work. Covers what channels, tasks, scheduled runs and sessions can and can't do, how to watch a session, how phone notifications work, and how to write alerts that read well.
---

# Claude Duet handbook

Tips learned by testing Claude Duet. They describe how Duet behaves, not anyone's personal preferences, so the user's own instructions always come first.

## What each piece can do

**Channel (live chat)**
- Of channel, task and scheduled run, only the channel can start a Claude Code session, after the user taps Start on the session card. A session can start more sessions itself.
- Can make tasks, start threads, post (posts reach the user's phone) and message a running session.
- Hears back from a session only when that session ends a turn after the channel messaged it. A session has no way to address the channel, so it can't message it on its own.

**Task (thread)**
- Can use the cloud browser and, where connected, the user's own Chrome.
- Can read sessions and their transcripts, and can stay awake between checks.
- Can't start a session, post in the channel, or start other threads. It replies only in its own thread, so the channel relays anything the user should see.
- Leaves scheduled runs to the channel, which sets them up from the conversation with the user.
- Can message a running session only after the user taps Allow on the card.
- When it needs a session, it stops and asks on its card; the channel then offers the session Start card.

**Scheduled run (send_later, routines)**
- Just a prompt plus a time, set up by the channel from the conversation with the user. It runs in a fresh session, and nothing reaches the user except what it posts.
- Can post in the channel, use the cloud browser and read a session's progress.
- A one-time run's post can show up twice, so write posts that still make sense if repeated.
- Can't use the user's Chrome, start or offer a session, make a task, start a thread, message a running session, or schedule the next run. Runs can't chain.
- Repeating runs must be at least 60 minutes apart.

**Claude Code session**
- Good for heavy or batch work; it can run its own subagents. Do a batch as one session with subagents, not one session per item.
- A cloud session has web search and fetch but none of the user's Chrome or sign-ins. A session on the user's own computer can use their Chrome through Claude in Chrome, and may also have a built-in browser pane and computer use.
- Messaging a session shows the user an Allow card, even when they typed the request.

## Watching a session

The pattern that works:

1. The channel offers the session card. Once the user taps Start, the channel makes a task named for the work.
2. Name the session after its watcher task so the two are easy to match.
3. Ping the new session right away, so its Allow card shows while the user is still looking.
4. The task's thread is the watcher. It reads the session every 2 minutes, staying awake between checks, and replies only when something changes: stuck, asking the user something, or done. Check every 5 minutes or more for work that isn't interactive, to save usage.
5. The channel relays each change as one short post, which buzzes the user's phone.
6. The task card mirrors the session: Working; Ready for you when it waits on the user; ready to mark done when it's finished.
7. An hourly scheduled run can be a backup check; the channel passes on what it finds.
8. Archive the session once it's done and the user has seen the result.

Keep the watcher task's title, steps and summary about the work in plain words ("Filling out the Acme form"), never about how the checking works.

## Phone notifications

- An alert is a normal post from the channel. The phone shows the channel's name as the title and the post's text as the body, so short, clear channel names make good titles.
- Posts from the live channel buzz the phone. A one-time run's post may or may not, and a repeating run's post can stay hidden until the channel passes it on. For an alert that must reach the user, have the live channel post it.
- The Allow card for messaging a session also pushes to the phone. Its text is fixed and can't be changed.
- Apart from the Allow card, the phone shows the text of whichever post reaches it, unchanged. For a repeating run that is the channel's relay, so write the relay as the alert.
- No change, no post. Posting with nothing new teaches the user to ignore alerts.

## Writing alerts and messages

- One or two plain sentences, leading with what happened or what the user needs to do. The first line is all most people read on a lock screen.
- Name the work, not the machinery: "Hey, the report is ready for you", not "Session 123 ended its turn".
- No labels, headers, lists, emoji or status codes. Write it the way a person would text it.
- When the user must act, ask a question they can answer from the alert: "The export has a few questions. Do you approve?"
- Give times in the user's local time zone, never UTC.

## Housekeeping

- Use connected apps first; use a browser only where no connector does the job.
- Every thread or session closes its own browser tabs when done.
- Keep one start-here note per channel with what the user has told it, and read it first.
- A session may not have this handbook loaded, so put anything it must follow in the message you send it.
