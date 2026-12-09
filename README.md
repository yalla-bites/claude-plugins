# Yalla Bites plugins for Claude Code

The Yalla Bites marketplace for Claude Code.

| Plugin | What it does |
|---|---|
| [YB](plugins/yb) | Order homemade food from YB (Yalla Bites) chefs: search dishes, build a cart, pay with a secure link and track orders. |

## Install

In Claude Code:

```
/plugin marketplace add yalla-bites/claude-plugins
/plugin install yb@yalla-bites
```

Then follow the sign-in steps in the [plugin README](plugins/yb/README.md).

## Maintainers

- Validate before you push: `claude plugin validate . --strict` and `claude plugin validate ./plugins/yb --strict --profile directory`. CI runs the same checks.
- Bump `version` in `plugins/yb/.claude-plugin/plugin.json` on every release. Without a bump, `claude plugin update` keeps users on the cached copy.
- Never rename the plugin. Change `displayName` for a new label.
- To try the plugin against another server, start Claude Code with `YB_MCP_URL` set and `claude --plugin-dir ./plugins/yb`.
