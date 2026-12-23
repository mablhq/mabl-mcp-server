# mabl MCP server

> [!IMPORTANT]
> This repository is deprecated. The mabl MCP server's documentation has moved
> to [mablhq/mabl-for-agents](https://github.com/mablhq/mabl-for-agents), where
> it ships with mabl's agent skills as one plugin for Claude Code, Cursor,
> GitHub Copilot, Codex, Gemini CLI and other coding agents.

The hosted server doesn't change. It's still at `https://mcp.mabl.com/mcp`, and
clients you've already connected keep working.

- [Connect a client](https://github.com/mablhq/mabl-for-agents#install)
- [Authentication](https://github.com/mablhq/mabl-for-agents/blob/main/docs/authentication.md)
- [Tools](https://github.com/mablhq/mabl-for-agents/blob/main/docs/TOOLS.md)

## If you installed the Gemini CLI extension from here

It keeps working, but it won't be updated again. The extension in
mabl-for-agents replaces it and adds mabl's skills. Both are named `mabl`, so
uninstall this one first:

```bash
gemini extensions uninstall mabl
gemini extensions install https://github.com/mablhq/mabl-for-agents
```

Then run `gemini` and authenticate with `/mcp auth mabl`.

## Support

- mabl help center: <https://help.mabl.com>
- Security disclosures: see [SECURITY.md](SECURITY.md)

## License

[MIT](LICENSE) © 2026 mabl, Inc.
