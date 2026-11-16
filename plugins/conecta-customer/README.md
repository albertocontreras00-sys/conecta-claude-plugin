# conecta-customer

Connects Claude Code to Conecta through `https://proxy.holaconecta.com/mcp/conecta`. You sign in with your existing Conecta account (OAuth), and the tools follow that account's organization and permissions.

The included skill tells Claude how to use the tools safely: confirm the exact change before any send, publish, delete, or payment action, and verify the result with a read afterwards.

## Install

In Claude Code 2.1.275 or later:

```
/plugin install conecta-customer --marketplace albertocontreras00-sys/conecta-claude-plugin
```

Then run `/mcp`, choose `conecta-customer`, and sign in with Conecta. More options are in the [repository README](../../README.md).
