# Claude Duet handbook

A bunch of little quirks and tricks for getting the most out of Claude Duet, packaged as a Claude skill so Claude reads them at the start of every Duet conversation.

<details>
<summary>What we've found</summary>

- Of live chat, tasks and scheduled runs, only the live chat can start a Claude Code session. A session can start more sessions itself.
- Scheduled runs can post and read sessions, but can't start anything, use your Chrome, or chain.
- Repeating scheduled runs need to be at least an hour apart.
- A task can watch a session every 2 minutes and speak up only when something changes.
- Messaging a session shows you an Allow card, unless the chat passes on something you typed in the last 10 minutes.
- A session answers the chat just by ending its turn. It can't report progress by message, so a task watches it.
- A chat with the lock icon can reach sessions on your computer, but only hears a session when its turn ends.
- Chat posts reach your phone with the chat's name as the title. A session can push too, under its own name.
- No single alert is sure to arrive: posts and pushes can be dropped while you're active in the app. A repeating run's post stays hidden until the chat passes it on.
- Good alerts are one or two human sentences: "Hey, the report is ready for you."
- Archive sessions once they're done and you've seen the result.

</details>

To add it: Customize > Plugins > Add > Add marketplace, enter `AaronFJung/claude-duet-handbook`, then add the plugin.

To have Claude Code sessions follow it too, add the plugin in Claude Code as well.
