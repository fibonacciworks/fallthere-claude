# Fallthere for Claude

The Fallthere plugin for Claude: it connects Claude to your Fallthere workspace through the Fallthere MCP server (`https://assistenti.fallthere.com/mcp`, OAuth sign-in), and adds a skill that tells Claude how to work in it.

## Install

In claude.ai or Claude Desktop: Customize, Plugins, Add, Add marketplace, then paste `fibonacciworks/fallthere-claude`, and install **fallthere**.

In Claude Code:

```
/plugin marketplace add fibonacciworks/fallthere-claude
/plugin install fallthere@fallthere
```

The first time, Claude opens the Fallthere page where you choose what it can do (read only, or also write) and in which teams. You can revoke it any time in Fallthere, Settings, Organization, Things and access, External assistants.

## Privacy and terms

https://fallthere.com/privacy/

## License

MIT
