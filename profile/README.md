<p align="center">
  <img src="https://raw.githubusercontent.com/nodstack/.github/main/profile/icon.png" width="96" alt="Nodstack icon: two playing cards, the front one with a red spade">
</p>

<h1 align="center">Nodstack</h1>

<p align="center">A decision inbox for personal coding agents.<br>Your agent asks, you answer on your iPhone, and the agent gets a structured reply.</p>

```mermaid
flowchart LR
  A["Pi · Claude Code · OpenCode · MCP client"] -->|Unix socket| B[Connector]
  B -->|HTTPS| C[Nodstack server]
  C <--> D[iPhone app]
```

## Repositories

| Repository | Purpose | Status |
| --- | --- | --- |
| [docs](https://github.com/nodstack/docs) | Setup, integrations and security limits | Start here |
| [connector](https://github.com/nodstack/connector) | Local connector, CLI and agent adapters | Early development |
| [mcp-server](https://github.com/nodstack/mcp-server) | Decision tools for stdio MCP clients | Early development |
| [sdk-typescript](https://github.com/nodstack/sdk-typescript) | Typed client and wire format | Early development, source only |
| [sdk-python](https://github.com/nodstack/sdk-python) | Python client | Planned |

The server and the iPhone app are not public yet. Nodstack adds checks for cooperative agents; it is not a sandbox. Read the [security limits](https://github.com/nodstack/docs#security-limits) before you use it.
