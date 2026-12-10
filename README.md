# Vibber plugins for Claude

This repository is a Claude Code plugin marketplace. It holds one plugin, `vibber`, which connects Claude to
[Vibber](https://vibber.ai).

Vibber gives Claude governed access to the systems your company has connected. Each person reaches only the tools their
organization has given them, and every call is recorded in the organization's audit log.

## Install

In Claude Code:

```
/plugin marketplace add vibber-ai/vibber-plugins
/plugin install vibber@vibber-plugins
```

Then run `/mcp`, choose `vibber` and sign in with your Vibber account. You need to be a member of an organization on
Vibber.

## What the plugin adds

One MCP server, `vibber`, at `https://gateway.vibber.ai/mcp`. Sign-in is OAuth in the browser; the plugin holds no key
and needs no configuration.

The tools you see depend on your organization: the connectors it has installed and the access your teams have to them.

## Support

Write to us from the app at [app.vibber.ai](https://app.vibber.ai), or open an issue here.

## Terms and privacy

- [Terms of Service](https://vibber.ai/terms)
- [Privacy notice](https://vibber.ai/privacy)
