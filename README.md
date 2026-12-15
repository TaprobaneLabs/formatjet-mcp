# FormatJet MCP server

<img src="assets/formatjet-logo.png" alt="FormatJet" width="96" height="96">

FormatJet's MCP server lets AI assistants and agents convert files: images, PDFs, Office documents, audio and video. It also turns documents into Markdown so the assistant can read them.

It's a hosted server, so there's nothing to install or run. You connect your client to:

```
https://mcp.formatjet.com/mcp
```

- **Transport:** Streamable HTTP
- **Auth:** your FormatJet API key, sent as `Authorization: Bearer <key>`
- **Docs:** https://formatjet.com/docs/mcp

## Get an API key

1. Sign up at https://formatjet.com. The free plan includes 300 credits a month.
2. Create a key at https://formatjet.com/app/api-keys.

Test keys (`fj_test_…`) convert for free, with smaller limits. Live keys (`fj_live_…`) use your credits. Anyone who has your key can spend your credits, so keep it out of shared files and repos.

## Add it to your client

### Cline

Open the MCP Servers panel, choose **Remote Servers**, and add a server named `formatjet` with the URL above. Then add the header to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "formatjet": {
      "type": "streamableHttp",
      "url": "https://mcp.formatjet.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_FORMATJET_API_KEY"
      }
    }
  }
}
```

### Claude Code

```sh
claude mcp add --transport http formatjet https://mcp.formatjet.com/mcp --header "Authorization: Bearer $FORMATJET_API_KEY"
```

### Cursor

In `~/.cursor/mcp.json` or a project's `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "formatjet": {
      "url": "https://mcp.formatjet.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_FORMATJET_API_KEY" }
    }
  }
}
```

### Docker MCP Toolkit

```sh
docker mcp server enable formatjet
docker mcp secret set formatjet.api_key=YOUR_FORMATJET_API_KEY
```

### Other clients

Any client that connects to a Streamable HTTP server with a custom header works the same way. Clients that only connect through an OAuth sign-in can't use FormatJet yet.

## Tools

| Tool | What it does |
| --- | --- |
| `list_formats` | Lists the conversions FormatJet runs, with each one's formats, options and credit cost. |
| `convert_file` | Converts a file from a public URL or base64 and returns the result. |
| `extract_markdown` | Turns a document (such as a PDF or Word file) into Markdown and returns it. |
| `create_upload` | Gives a URL to upload a local file that's too large for base64. |
| `create_job` | Starts a conversion job, including multi-step jobs and merges, and answers at once. |
| `get_job` | Gets a job's status and its results once it ends. |
| `delete_file` | Deletes a job's files before their retention ends and returns a signed receipt. |

Text results (Markdown, CSV, JSON and similar) up to 50,000 characters come back in the tool's answer. Other files come back as download links that expire.

## Credits and limits

Each conversion costs what it costs through the FormatJet API, from the same credits. A failed conversion costs nothing. See https://formatjet.com/docs/guides/limits.

## Support

- Email: support@formatjet.com
- Docs: https://formatjet.com/docs
- Privacy: https://formatjet.com/legal/privacy
- Security: https://formatjet.com/security

This repository holds the server's documentation and registry metadata. The server itself is hosted by FormatJet.
