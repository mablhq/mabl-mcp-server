# Security policy

## Reporting a vulnerability

If you discover a security vulnerability in the mabl MCP server or in mabl,
please report it privately. **Do not** open a public GitHub issue for security
matters.

- Email: <security@mabl.com>
- Or follow the disclosure guidance in the
  [mabl help center](https://help.mabl.com).

Please include enough detail to reproduce the issue (affected endpoint,
request/response, and impact). We will acknowledge your report and keep you
updated as we investigate and remediate.

## Scope

This repository contains only public documentation and the registry listing for
the hosted mabl MCP server. The server itself is operated by mabl at
`mcp.mabl.com`. Reports about the running service, authentication, or any mabl
product should go through the channels above.

## Handling of credentials

The mabl MCP server authenticates via OAuth against your mabl identity and never
asks you to paste API keys or secrets into your MCP client configuration. Never
share bearer tokens issued to your client. If you believe a token has been
exposed, revoke the client's access from your mabl account settings and
reconnect to obtain a fresh token.
