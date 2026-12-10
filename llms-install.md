# Installing the Chiostro connector

These notes are for an AI assistant that is helping a user connect Chiostro.

Chiostro is a remote MCP server. There is nothing to download, build or run locally, and no API key.

**What the user needs:** a Chiostro account, on trial or subscribed (https://chiostro.legal), and, in Claude, a plan that lets you add connectors.

1. **Claude.** In Claude open Settings, then Connectors, and search for "Chiostro" among the available connectors. The user presses "Connect", signs in on the Chiostro page that Claude opens, and confirms the connection. On team plans the administrator adds it once; then each person connects it with their own Chiostro account. It can also be added as a custom connector with the address `https://chiostro.legal/mcp`.
2. **Other MCP clients.** Add a remote server (Streamable HTTP) at `https://chiostro.legal/mcp`. The client must support OAuth sign-in for remote MCP servers: the user signs in on the Chiostro page that the client opens. Chiostro tests the connector with Claude.

Do not ask the user for passwords, keys or access tokens: the sign-in happens on the Chiostro page that the client opens.

Documentation: https://chiostro.legal/en/connector · Support: ciao@chiostro.legal
