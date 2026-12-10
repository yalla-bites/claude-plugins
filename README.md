# Yalla Bites plugins for Claude Code

The Yalla Bites marketplace for Claude Code.

| Plugin | What it does |
|---|---|
| [Yalla Bites](plugins/yb) | Order homemade food from YB (Yalla Bites) chefs: search dishes, build a cart, pay with a secure link and track orders. |

## Install

In Claude Code:

```
/plugin marketplace add yalla-bites/claude-plugins
/plugin install yalla-bites@yalla-bites
```

Then follow the sign-in steps in the [plugin README](plugins/yb/README.md).

## Maintainers

- Validate before you push: `claude plugin validate . --strict` and `claude plugin validate ./plugins/yb --strict --profile directory`. CI runs the same checks.
- Bump `version` in `plugins/yb/.claude-plugin/plugin.json` on every release. Without a bump, `claude plugin update` keeps users on the cached copy.
- Never rename the plugin. Change `displayName` for a new label.
- To test against staging, point the `url` in `plugins/yb/.mcp.json` at the staging server locally, start Claude Code with `claude --plugin-dir ./plugins/yb`, and don't commit that change. The directory requires a fixed public URL.
- Keep skills free of `allowed-tools`: the directory accepts tools beyond Read, Grep, Glob and LS only from Verified organizations.
