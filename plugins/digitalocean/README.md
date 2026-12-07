# DigitalOcean

Build, deploy, manage, and troubleshoot applications and infrastructure on
DigitalOcean from your AI assistant. This plugin connects the assistant to the
hosted DigitalOcean MCP server and adds skills that guide it through common
product workflows.

## Skills

Skills load automatically when a request matches their description.

Browse the available skills in [`skills/`](skills/).

## MCP server

This plugin connects to DigitalOcean's hosted MCP server:

| Server       | Endpoint                           |
| ------------ | ---------------------------------- |
| digitalocean | `https://mcp.digitalocean.com/mcp` |

Skills may also read public pages from `docs.digitalocean.com`.

### Functions MCP server access keys (`mcp-do-*`)

When you use DigitalOcean Functions data-plane tools (actions, packages, or
activations), the hosted DigitalOcean MCP server automatically creates and
caches short-lived (24-hour) namespace access keys whose names start with
`mcp-do-`, and cleans up orphaned `mcp-do-*` keys from previous sessions.
These keys belong to the MCP server for internal authentication — do not
reuse or manually delete them, as deleting one causes the server to recreate
it on the next call and revoked keys still count toward the team's 200-key
limit.

## Optional CLI dependency (`doctl`)

Most workflows run through the hosted DigitalOcean MCP server and do not
require local CLI tools. Some skills also use the
[`doctl`](https://docs.digitalocean.com/reference/doctl/) CLI (installed and
authenticated locally via `doctl auth init`) for operations not exposed by the
MCP server — such as multi-file Functions deploys, Container Registry login,
and `kubeconfig` setup — or as a fallback when the MCP server is not connected.
See each skill's `SKILL.md` for details.

## Support

- **Plugin bugs, skill feedback, or feature requests**: open an issue in
  [digitalocean/agent-plugins](https://github.com/digitalocean/agent-plugins/issues).
- **DigitalOcean account, billing, or platform support**: open a ticket in the
  [DigitalOcean Support Portal](https://cloudsupport.digitalocean.com/s/) or
  browse [DigitalOcean Support Docs](https://docs.digitalocean.com/support/).

## License

Licensed under the MIT License, see [LICENSE](https://github.com/digitalocean/agent-plugins/blob/main/LICENSE) for details.