# Dealroom plugin for Claude Code

One install gives Claude Code three things:

| Component           | What it is                                                                                                              |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `dealroom` server   | The Dealroom MCP server at `https://mcp.dealroom.app/mcp`. Claude Code signs you in with your Dealroom account (OAuth). |
| `dealroom-research` | The research skill: verify identity by id, triangulate, keep Dealroom data apart from web sources, name coverage gaps.  |
| `dealroom-cli`      | How to install, log in to and use the `dealroom` CLI for exports and scripts.                                           |

## Install

```bash
claude plugin marketplace add dealroom/agent-plugins
claude plugin install dealroom@dealroom
```

Then run `/mcp`, choose `plugin:dealroom:dealroom` and sign in with your
Dealroom account. Access needs a Dealroom plan that includes the MCP server.

To try a local checkout without installing: `claude --plugin-dir plugins/dealroom`.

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
