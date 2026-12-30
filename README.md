I like building products from nothing. I joined [ClearFeed](https://clearfeed.ai) in 2021 as the first engineer, built the backend from scratch, and have since worked on most of the product: integrations, AI agents, new channels like WhatsApp and Teams, and some of the UI. I now lead engineering work across a [team of 15+ people](https://www.deepaknayak.online/work/leading-the-team), based in Bengaluru.

With coding agents I can now build most things end to end. Recently I built a whole new messaging channel for ClearFeed that way.

ClearFeed is a support desk that works inside the tools people already chat on, like Slack, Teams and WhatsApp. It takes in over 10 million events a day.

Most of my work is in ClearFeed's private repos, under [deepaknyk](https://github.com/deepaknyk). The public ones are here.

## Projects

- [afterthought](https://github.com/deepunyk/afterthought): a desktop app that reads each new screenshot with a vision model and turns the important ones into tasks with reminders. You can search the rest by describing what was in them. [Download](https://github.com/deepunyk/afterthought/releases/latest) or read [how it works](https://www.deepaknayak.online/blog/afterthought-screenshots-that-remember).
- [runway](https://github.com/deepunyk/runway): a startup strategy game that runs in the browser. You take one founder from a bedroom to an IPO. [Play it](https://deepunyk.github.io/runway/) or read [how it came together](https://www.deepaknayak.online/blog/runway-a-startup-game).
- [slack-sim](https://github.com/deepunyk/slack-sim): fires signed Slack events at a local app, so a bot can be tested without a workspace or a tunnel.
- [async-context-store](https://github.com/deepunyk/async-context-store): typed async context in Node.js, built on AsyncLocalStorage. I needed it for [logging](https://www.deepaknayak.online/blog/business-context-logging-with-async-hooks).

## Open source

I also contribute to open source projects I use. So far I have 15 merged fixes across 10 projects, including TanStack AI, FastMCP, Hono, BullMQ and Slack's SDKs. A few of them:

- [TanStack/ai#2694](https://github.com/TanStack/ai/pull/2694): keep canceled and timed-out OpenRouter requests from hanging after Node collects garbage.
- [punkpeye/fastmcp#775](https://github.com/punkpeye/fastmcp/pull/775): keep users signed in when the host of a client's metadata document is down for a moment.
- [honojs/middleware#2412](https://github.com/honojs/middleware/pull/2412): keep a resumed MCP stream open when the old connection closes late.
- [taskforcesh/bullmq#5421](https://github.com/taskforcesh/bullmq/pull/5421): keep flow jobs without options in the same trace as the rest of the flow.
- [slackapi/slack-github-action#666](https://github.com/slackapi/slack-github-action/pull/666): log the reason a request failed when errors are not fatal.

The full list is on [my projects page](https://www.deepaknayak.online/projects).

## Writing

I write up the problems I run into at work. A few recent ones:

- [How I Run Coding Agents](https://www.deepaknayak.online/blog/how-i-run-coding-agents)
- [Three Months of Database Fixes](https://www.deepaknayak.online/blog/three-months-of-database-fixes)
- [One Noisy Conversation and a FIFO Queue](https://www.deepaknayak.online/blog/one-noisy-conversation-and-a-fifo-queue)
- [Sixty Days of Out-of-Memory Crashes](https://www.deepaknayak.online/blog/sixty-days-of-out-of-memory-crashes)

All posts are on [my blog](https://www.deepaknayak.online/blog).

## Contact

The best way to reach me is email: [deepaknayak.work@gmail.com](mailto:deepaknayak.work@gmail.com). I'm also on [LinkedIn](https://www.linkedin.com/in/deepak-nayak-in/), and there's more on [my website](https://www.deepaknayak.online/).
