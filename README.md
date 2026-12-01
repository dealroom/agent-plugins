# Dealroom agent plugins

Plugins that bring [Dealroom](https://dealroom.co) data on startups, investors,
funding rounds and ecosystems into AI agents.

## Claude Code

```bash
claude plugin marketplace add dealroom/agent-plugins
claude plugin install dealroom@dealroom
```

Then run `/mcp`, choose `plugin:dealroom:dealroom` and sign in with your
Dealroom account. Access needs a Dealroom plan that includes the MCP server.

The `dealroom` plugin gives Claude Code:

| Component           | What it is                                                                        |
| ------------------- | --------------------------------------------------------------------------------- |
| `dealroom` server   | The Dealroom MCP server at `https://mcp.dealroom.app/mcp`, signed in with OAuth.  |
| `dealroom-research` | A research skill: verify companies by id, triangulate, and name gaps in coverage. |
| `dealroom-cli`      | How to install, log in to and use the `dealroom` CLI for exports and scripts.     |

A new version reaches installed plugins when Claude Code refreshes the
marketplace. To update now: `claude plugin update dealroom@dealroom`.

## Terms and privacy

Calls go to Dealroom under your account. Your use of Dealroom data through the
plugin is governed by the
[Dealroom Terms and Conditions](https://dealroom.co/terms-and-conditions) and the
[Dealroom Privacy Policy](https://dealroom.co/privacy-policy).

## License

The plugin files are licensed under the [Apache License 2.0](LICENSE). The
license covers the plugin, not the Dealroom service or its data.

## Trademarks

Dealroom and the Dealroom logo are trademarks of Dealroom.co B.V. The
Apache-2.0 license covers the plugin files only; it does not grant permission to
use the Dealroom name or logo, except to describe where the plugin comes from.

## Contributing

This repository is published automatically and does not accept pull requests.
Changes made here are overwritten by the next publish. Questions or problems:
[dealroom.co](https://dealroom.co).
