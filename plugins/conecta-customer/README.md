# conecta-customer

Connects Claude Code to Conecta through `https://proxy.holaconecta.com/mcp/conecta`. You sign in with your existing Conecta account (OAuth), and the tools follow that account's organization and permissions.

The included skill tells Claude how to use the tools safely: confirm the exact change before any send, publish, delete, or payment action, and verify the result with a read afterwards.

## Install

In Claude Code 2.1.275 or later:

```
/plugin install conecta-customer --marketplace albertocontreras00-sys/conecta-claude-plugin
```

Then run `/mcp`, choose `conecta-customer`, and sign in with Conecta. More options are in the [repository README](../../README.md).

## Conecta connector

This plugin uses the Conecta connector, the same server Claude.ai, Claude Desktop and Cowork connect to. The connector gives Claude the Conecta tools. The plugin adds the skill on top, so Claude Code uses those tools safely.

To use Conecta in Claude.ai, Claude Desktop or Cowork without the plugin, add a custom connector with this URL and sign in with Conecta:

```
https://proxy.holaconecta.com/mcp/conecta
```

The plugin and the connector use the same Conecta sign-in, permissions and tools. The Hola Conecta connector is in review for Anthropic's connector directory. Once it's listed, you can add it from the directory instead of entering the URL.
