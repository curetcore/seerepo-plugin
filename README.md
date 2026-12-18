# SeeRepo for Claude Code

SeeRepo reads your GitHub repo on every push and keeps a map of it. This plugin connects Claude Code to that map, so your agent
asks it before grepping and opening files.

What your agent gets, with the file and line behind each answer:

- `explain`: what each module does, how the product runs, and what the tests reach.
- `search`: where something lives, by name or by phrase.
- `impact`: every file that breaks if one file or export changes, before it changes.
- `health`: what is worth fixing, in order, and whether you can ship.
- `what_changed`: the commits since a date, in plain words.
- `plans`: the project's plans, how far each one got and what comes next.

## Install

```
/plugin marketplace add curetcore/seerepo-plugin
/plugin install seerepo@seerepo
```

Then run `/mcp`, pick `seerepo` and sign in with GitHub in the browser. You need a SeeRepo plan and your repo connected at
[seerepo.com](https://seerepo.com).

## Diagrams of anything

The same marketplace carries [diagram-design](https://github.com/cathrynlavery/diagram-design) by Cathryn Lavery (MIT), for
diagrams of any topic, not only your repo, as self-contained HTML and SVG:

```
/plugin install diagram-design@seerepo
```

It installs from its own repo and stays up to date there. It isn't part of SeeRepo: its license, its author and its updates are
its own.

## What's inside

- `.mcp.json`: the remote MCP server, `https://seerepo.com/api/mcp`, with OAuth. The same server as the SeeRepo connector in
  Claude's directory.
- `skills/seerepo/SKILL.md`: when to ask the map, and what to do when something fails.

No hooks and no commands: nothing runs unless your agent calls a tool.

## What goes to SeeRepo

Each tool call sends its arguments to seerepo.com: the repo's name, and the path, name or phrase asked about. Changes (marking a
finding false, ignoring a path) take two steps and your yes. The `report` tool sends SeeRepo's team one thing the agent noticed
about SeeRepo, with a file and line; never code and never the conversation, and secrets are redacted. Details in the
[privacy policy](https://seerepo.com/privacy-policy).

## License

The files of this plugin are MIT. diagram-design is MIT, © 2025 Cathryn Lavery, and its notice travels with it. SeeRepo itself is a paid service, under its [terms](https://seerepo.com/tos).
