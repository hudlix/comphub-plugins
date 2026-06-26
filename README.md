# CompHub plugins for Claude Code

A [Claude Code plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces)
for CompHub tooling. Currently ships one plugin:

- **CompHub Continuity** (`comphub`) — per-repo committed AI session memory, exposed as the
  `/comphub` command. See its
  [skill](plugins/comphub/skills/comphub/SKILL.md).

## Install

```text
# 1. Add this marketplace (from GitHub, once published)
/plugin marketplace add hudlix/comphub-plugins

#    …or from a local clone while developing
/plugin marketplace add ./comphub-plugins

# 2. Install the plugin
/plugin install comphub@hudlix

# 3. Use it in any repo
/comphub help
/comphub standardize     # create .comphub/ in the current repo
```

Update later with `/plugin marketplace update hudlix` (or `/plugin update comphub@hudlix`).

## What you get

`/comphub` brings CompHub's **Continuity** workspace to the command line:

| Command | What it does |
| --- | --- |
| `recall` | Restore context from prior sessions (the default) |
| `start [title]` | Branch `feat/<slug>` and open a new session |
| `log [title]` | Checkpoint the active session |
| `end` | Finalize the session, commit (signed-off), and open a PR |
| `resume [id]` | Re-enter an in-progress session |
| `todo [add\|list\|done]` | Manage the repo to-do backlog |
| `pick [id]` | Pull a to-do item into the active session |
| `loop [tasks]` | Work a confirmed batch autonomously — one branch + PR each |
| `standardize` | Create the `.comphub/` skeleton in a repo |

**Git is the system of record.** The memory lives in each repo's committed `.comphub/`
folder; this plugin only provides the local `/comphub` behavior that reads and writes it.

## Layout

```
comphub-plugins/
├── .claude-plugin/
│   └── marketplace.json          # the marketplace (name: hudlix)
└── plugins/
    └── comphub/
        ├── .claude-plugin/
        │   └── plugin.json        # the plugin manifest (name: comphub)
        └── skills/
            └── comphub/
                └── SKILL.md       # the /comphub skill
```

## License

Apache-2.0.
