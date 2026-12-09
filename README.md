# Yalla Bites plugins for Claude Code

The Yalla Bites marketplace for Claude Code.

| Plugin | What it does |
|---|---|
| [yalla-bites](plugins/yalla-bites) | Order homemade food from Yalla Bites chefs: search dishes, build a cart, pay with a secure link and track orders. |

## Install

In Claude Code:

```
/plugin marketplace add yalla-bites/claude-plugins
/plugin install yalla-bites@yalla-bites
```

Then follow the sign-in steps in the [plugin README](plugins/yalla-bites/README.md).

## Maintainers

- Validate before you push: `claude plugin validate . --strict` and `claude plugin validate ./plugins/yalla-bites --strict --profile directory`. CI runs the same checks.
- Bump `version` in `plugins/yalla-bites/.claude-plugin/plugin.json` on every release. Without a bump, `claude plugin update` keeps users on the cached copy.
- Never rename the plugin. Change `displayName` for a new label.
- To try the plugin against another server, start Claude Code with `YALLA_BITES_MCP_URL` set and `claude --plugin-dir ./plugins/yalla-bites`.
