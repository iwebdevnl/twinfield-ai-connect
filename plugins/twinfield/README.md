# Twinfield AI Connect (Claude Code plugin)

Connects Claude Code to your Twinfield administration through the hosted MCP server at
`https://mcp-twinfield.iwebdevelopment.com`. You sign in with your Twinfield account in the
browser on first use, so there are no tokens to paste into a config file.

```
/plugin marketplace add iwebdevnl/twinfield-ai-connect
/plugin install twinfield-ai-connect@iwebdevnl-twinfield
/reload-plugins
/mcp
```

The last command signs you in. Full documentation and the client compatibility matrix are in the
[repository README](https://github.com/iwebdevnl/twinfield-ai-connect).

## What is in this plugin

| Component | Contents |
|---|---|
| MCP server | One hosted HTTP server (`.mcp.json`), sign-in in the browser |
| Commands | 4 slash commands, prefixed `twinfield-` |
| Skills | None. The server ships its own routing guidance for Twinfield |

The plugin ships `defaultEnabled: false`, so it stays off until you enable it. That is deliberate:
the MCP server is a paid subscription and the tools reach your live administration.

## Commands

Command names carry a `twinfield-` prefix so they do not collide with the Exact Online and AFAS
plugins, which offer the same four reports.

| Command | Does |
|---|---|
| `/twinfield-balans [periode]` | Balance sheet and general ledger totals, via `GLTotals` |
| `/twinfield-omzet [jaar]` | Revenue per customer per month |
| `/twinfield-openstaande-debiteuren [administratie]` | Outstanding receivables, via `OpenInvoice` |
| `/twinfield-ouderdomsanalyse [peildatum]` | Aging analysis of open items |

For standard profit and loss, balance sheet and trial balance work, Twinfield's `GLTotals` already
returns summed amounts per ledger account per period, so no analysis tool is needed. `analyze_data`
is for large custom aggregations and long-period trends, and requires a synced office on the Trial
or Analytics plan.

## Support

Questions about the product go to <support@iwebdevelopment.com>. Bugs in this plugin go to the
[issue tracker](https://github.com/iwebdevnl/twinfield-ai-connect/issues). Security reports:
see [SECURITY.md](https://github.com/iwebdevnl/twinfield-ai-connect/blob/main/SECURITY.md).

MIT licensed. Twinfield is a trademark of Wolters Kluwer. This plugin is built by iWebDevelopment
and is not affiliated with or endorsed by Wolters Kluwer.
