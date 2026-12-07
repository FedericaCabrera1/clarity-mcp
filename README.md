# Clarity Voice Planner: MCP server

[Clarity](https://www.withclarity.online) is an iPhone, iPad and Mac app where you say or type everything on your mind, in any order, and get it back as separate tasks, with a clear view of what it saved.

This repository documents Clarity's MCP server. With it, ChatGPT, Claude or any other MCP client can read and add to the same to-do list you see in the app. Plan something in a chat, say "add this to my Clarity list", and the tasks are there when you open Clarity.

- Website: https://www.withclarity.online
- Step-by-step guide for ChatGPT and Claude: https://www.withclarity.online/connect
- App Store: https://apps.apple.com/us/app/clarity-voice-planner/id6751137571
- Official MCP Registry: `online.withclarity/clarity-voice-planner` ([server.json](server.json))

## Endpoint

| | |
|---|---|
| URL | `https://www.withclarity.online/mcp` |
| Transport | Streamable HTTP (remote) |
| Sign-in | OAuth, with the same account you use in the Clarity app: email and password, Google, or Apple. With Apple, the sign-in page shows a short code; add it as a task in Clarity and you are connected. |

## Tools

| Tool | What it does |
|---|---|
| `list_tasks` | Shows today, the next days, Later, tasks from past days, everything, done, or your lists |
| `add_tasks` | Adds one or more tasks, with a day, a time or a list if you give one |
| `complete_tasks` | Checks off tasks, steps or list items |
| `update_task` | Changes a task's title, notes, day, time or done state |

None of the tools can delete anything. You can disconnect at any time from ChatGPT or Claude.

## ChatGPT

Clarity is in the ChatGPT app directory as **Clarity Voice Planner**. Install it, select "Sign in with Clarity Voice Planner", then type `@` in a chat and choose it. No Clarity account yet? "Use without an account" still lets ChatGPT save the list you made in the conversation to Clarity, with a link to open it in the app.

## Claude

In Claude, open Customize, then Connectors, select Add, then Add custom connector. Name it `Clarity` and use `https://www.withclarity.online/mcp` as the address, then Connect and sign in.

The full guide, with a screenshot for every step, is at https://www.withclarity.online/connect.

## Try it

```
Add "Buy printer ink" to my Clarity list for tomorrow at 10:00.
```

```
What do I have on my Clarity list this week?
```

## Try it on Glama

[![Clarity Voice Planner MCP connector](https://glama.ai/mcp/connectors/online.withclarity/clarity-voice-planner/badges/score.svg)](https://glama.ai/mcp/connectors/online.withclarity/clarity-voice-planner)

Clarity Voice Planner is listed on [Glama](https://glama.ai/mcp/connectors/online.withclarity/clarity-voice-planner). There you can browse its tools, check its quality score and test it online with the [MCP Inspector](https://glama.ai/mcp/inspector) before you connect it.

## About

Clarity is made by Federica Cabrera Doglio. The server is hosted by Clarity and its source code is not public; this repository is its documentation. Privacy policy: https://www.withclarity.online/privacy-policy

Stuck on a step? Write to withclarity.app@gmail.com and say which step.
