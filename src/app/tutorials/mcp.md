---
description: "Learn how to integrate AI models and agents with Caido using the Caido MCP Server."
---

# Using a Caido MCP Server

In this tutorial, you will learn how to integrate a Caido MCP Server to be used with Cursor and Claude Code.

## Caido MCP Server

The community developed [Caido MCP Server](https://github.com/c0tton-fluff/caido-mcp-server) provides AI models/agents with a variety of tools and controlled access to project data.

::: warning
The Caido MCP Server is **not** officially affiliated with Caido.

As with any third-party projects, ensure to review the code and assess the potential security risks before installation and execution.
:::

With contextual awareness of a project's proxied traffic, extensions, and configurations - the Caido MCP Server gives you the ability to instruct AI assistants to:

- Intercept and forward traffic.
- Filter traffic with HTTPQL query statements.
- Send requests via Replay.
- List Automate and Replay sessions.
- Obtain request/response data.
- Create and list findings and scope presets.
- Discover the recorded endpoints in the Sitemap.
- List and switch between projects.
- List workflows and filter presets.

[View a complete list of the individual tools.](https://github.com/c0tton-fluff/caido-mcp-server?tab=readme-ov-file#mcp-tools)

### Installation

To install the latest Caido MCP Server on Linux or macOS:

```bash
curl -fsSL https://raw.githubusercontent.com/c0tton-fluff/caido-mcp-server/main/install.sh | bash
```

The installer places the binary in `~/.local/bin`. Add that directory to your `PATH` if it is not already included.

On Windows, or if you prefer another method, download a pre-built binary from [Releases](https://github.com/c0tton-fluff/caido-mcp-server/releases) or install with the Go toolchain (_Go 1.25 or later_):

```bash
go install github.com/c0tton-fluff/caido-mcp-server/v4/cmd/caido-mcp-server@latest
```

The Go install places the binary in `$(go env GOPATH)/bin`.

[View alternative installation methods.](https://github.com/c0tton-fluff/caido-mcp-server?tab=readme-ov-file#1-install)

### Configuration

Once the server is installed, connect it to Caido. Launch Caido first, then choose one of the following authentication methods.

#### Access token

This server authenticates with the access token from your local Caido login session. A Caido Cloud Personal Access Token (_prefixed `caido_`_) will **not** authenticate against a local instance.

1. Open the Caido developer tools (_`CTRL`+`SHIFT`+`I`_) and run the following in the **Console** tab:

```javascript
JSON.parse(localStorage.CAIDO_AUTHENTICATION).accessToken
```

2. Copy the returned token. You will pass it to the MCP client as the `CAIDO_ACCESS_TOKEN` environment variable.

::: info
This token expires after about 7 days. For a long-lived setup, use the OAuth device flow below, which refreshes automatically.
:::

#### OAuth device flow

1. Execute the `login` command with the listening address of the Caido instance as the value of the `CAIDO_URL` environment variable.

::: code-group
```bash [Linux/macOS]
CAIDO_URL=http://127.0.0.1:8080 caido-mcp-server login
```

```powershell [Windows]
$env:CAIDO_URL = "http://127.0.0.1:8080"
caido-mcp-server.exe login
```
:::

2. **Click** on the `Allow` button to authorize the server.

<img alt="OAuth client authorization." src="/_images/mcp_auth.png" width=350px center>

The token is saved under `~/.caido-mcp/tokens/`. Use the same `CAIDO_URL` value in both the `login` command and your MCP client configuration.

## Configuring an MCP Client

Once the server is installed and you are authenticated, models/agents can be configured as clients.

Replace the value of the `command` key with the full path to your `caido-mcp-server` binary. After the install script, this is typically `~/.local/bin/caido-mcp-server`. After a Go install, this is typically `$(go env GOPATH)/bin/caido-mcp-server`.

If you authenticated with an access token, add `CAIDO_ACCESS_TOKEN` to the `env` object. If you used the OAuth device flow, omit that variable.

::: tip
To advertise 2 tools instead of the full tool list, add `--code-mode` to the `args` array: `["serve", "--code-mode"]`.
:::

### Cursor

To use the Caido MCP Server with the Cursor desktop application:

1. Create a `~/.cursor/mcp.json` file with the following content.

::: code-group
```json [Linux/macOS]
{
  "mcpServers": {
    "caido": {
      "command": "/Users/ninjeeter/.local/bin/caido-mcp-server",
      "args": ["serve"],
      "env": {
        "CAIDO_URL": "http://127.0.0.1:8080"
      }
    }
  }
}
```

```json [Windows]
{
  "mcpServers": {
    "caido": {
      "command": "C:\\Users\\ninje\\go\\bin\\caido-mcp-server.exe",
      "args": ["serve"],
      "env": {
        "CAIDO_URL": "http://127.0.0.1:8080"
      }
    }
  }
}
```
:::

2. Ensure Caido is running and listening at the same address as the value of the `CAIDO_URL` environment variable (_e.g. `http://127.0.0.1:8080`_).

3. Restart Cursor (_or **click** on **View** in the navigation bar, select **Command Palette...**, and select **Developer: Reload Window**_).

::: tip
To verify the configuration, **click** on the <code><Icon icon="fas fa-gear" /></code> button to access the **Cursor Settings** and select **Tools & MCP**.

<img alt="Installed MCP Servers list." src="/_images/mcp_cursor.png" no-shadow center>
:::

4. **Click** on the `+ New Chat` button.

5. To verify the connection, submit the message "Send a Replay request to example.com".

::: warning
Consider the reduction in oversight before selecting `Allowlist MCP Tool`.

<img alt="Allowlist MCP tool." src="/_images/mcp_allowlist.png" no-shadow center>
:::

A new Replay session will be created and a summary of the request and response will be returned.

<img alt="Replay request and response summary." src="/_images/mcp_cursor_replay.png" width=500px center>

### Claude CLI

To use the Caido MCP Server with the Claude CLI tool:

1. In the configuration object of the `~/.claude.json` file, add the following `mcpServers` object as a field.

::: code-group
```json [Linux/macOS]
"mcpServers": {
  "caido": {
    "type": "stdio",
    "command": "/Users/ninjeeter/.local/bin/caido-mcp-server",
    "args": ["serve"],
    "env": {
      "CAIDO_URL": "http://127.0.0.1:8080"
    }
  }
}
```

```json [Windows]
"mcpServers": {
  "caido": {
    "type": "stdio",
    "command": "C:\\Users\\ninje\\go\\bin\\caido-mcp-server.exe",
    "args": ["serve"],
    "env": {
      "CAIDO_URL": "http://127.0.0.1:8080"
    }
  }
}
```
:::

2. Save the changes to `.claude.json`.

3. Start a Claude session.

```bash
claude
```

4. To verify the connection, submit the message "Send a Replay request to example.com".

::: warning
Consider the reduction in oversight before selecting `2. Yes, and don't ask again for caido - caido_send_request commands in...`.

<img alt="Claude CLI authorization prompt." src="/_images/mcp_claude.png" no-shadow center>
:::

A new Replay session will be created and a summary of the request and response will be returned.

<img alt="Replay request and response summary." src="/_images/mcp_claude_replay.png" width=500px center>
