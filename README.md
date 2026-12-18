# Claude Duet handbook

A bunch of little quirks and tricks for getting the most out of Claude Duet, packaged as a Claude skill so Claude reads them at the start of every Duet conversation.

<details>
<summary>What we've found</summary>

- Of live chat, tasks and scheduled runs, only the live chat can start a Claude Code session. A session can start more sessions itself.
- Scheduled runs can post and read sessions, but can't start anything, use your Chrome, or chain.
- Repeating scheduled runs need to be at least an hour apart.
- A task can watch a session every 2 minutes and speak up only when something changes.
- Messaging a session shows you an Allow card.
- Phone alerts are just channel posts: the title is the channel name, the body is the post.
- Posts from the live chat buzz your phone. A one-time run's post may or may not, and a repeating run's post can stay hidden until the chat passes it on.
- Good alerts are one or two human sentences: "Hey, the report is ready for you."
- Archive sessions once they're done and you've seen the result.

</details>

To add it: Customize > Plugins > Add > Add marketplace, enter `AaronFJung/claude-duet-handbook`, then add the plugin.

To have Claude Code sessions follow it too, add the plugin in Claude Code as well.
