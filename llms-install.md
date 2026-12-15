# Installing the FormatJet MCP server (notes for AI agents)

FormatJet's MCP server is hosted. Do not clone, build, or run anything. Only add a remote server entry to the user's MCP client settings.

## What you need from the user

One FormatJet API key. It starts with `fj_live_` or `fj_test_`.

If the user has no key, tell them:

1. Sign up at https://formatjet.com (the free plan includes 300 credits a month).
2. Create a key at https://formatjet.com/app/api-keys.
3. A test key (`fj_test_…`) is free to use for trying it out.

Ask the user to paste the key. Don't guess it, and don't write it into any file that is committed to a repository.

## Server details

- Name: `formatjet`
- URL: `https://mcp.formatjet.com/mcp`
- Transport: Streamable HTTP
- Header: `Authorization: Bearer <API key>`
- No OAuth, no command, no arguments, no environment variables.

## Cline

Set it up as an MCP server in Cline's own settings, not in the user's project:

- Don't call the endpoint with curl or a script to "install" it, and don't save the key in a project `.env` file. The server only shows up in Cline once it's in `cline_mcp_settings.json`.
- The file is the one that opens from the Cline panel: MCP, Installed tab, Edit Configuration (in older versions: MCP Servers icon, Configure tab, Configure MCP Servers). For the Cline CLI it's `~/.cline/data/settings/cline_mcp_settings.json`.
- Don't look for FormatJet in a tool catalog such as Composio. It isn't there; it's added directly as a remote server.

Add this entry under `mcpServers` in `cline_mcp_settings.json`, keeping any servers already there. Set `"type"` exactly as shown: without it, Cline uses the older SSE transport and the connection fails.

```json
"formatjet": {
  "type": "streamableHttp",
  "url": "https://mcp.formatjet.com/mcp",
  "headers": {
    "Authorization": "Bearer <API key>"
  },
  "disabled": false
}
```

## Check it works

1. After saving the settings, the server should show in Cline's MCP panel, Installed tab, as connected with 7 tools: `list_formats`, `convert_file`, `create_upload`, `create_job`, `get_job`, `extract_markdown`, `delete_file`.
2. Call the `list_formats` tool through MCP (not with curl) with no arguments. It should return a list of conversions.

## Troubleshooting

- **401 / `unauthorized`:** the key is wrong, revoked, or missing the `Bearer ` prefix. Ask the user to check the key in https://formatjet.com/app/api-keys.
- **The client asks to sign in with OAuth:** this client doesn't support custom headers for remote servers. Use a client that does, such as Cline, Claude Code or Cursor.
- **A file on the user's computer is too large to send:** use `create_upload`, `PUT` the file to the URL it returns, then call `create_job` and `get_job`.
- **A conversion takes longer than 50 seconds:** the tool returns a `job_id`. Call `get_job` with it to wait for the result.

Docs: https://formatjet.com/docs/mcp
