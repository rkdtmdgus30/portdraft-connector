# Portdraft

[![Portdraft](./logo.svg)](https://portdraft.pages.dev)

Check a migration before changing production. The Portdraft connector gives Grok Build, Cursor and other compatible MCP clients a read-only rehearsal and an aggregate preflight check. No database credentials or sign-in required. Free, subject to availability and usage limits.

## Connect

1. Open [Portdraft](https://portdraft.pages.dev/#connect) to try the browser test or copy your client's setup.
2. In a client that supports Agent Plugins 1.0, add this repository using the client's plugin import flow if available. Alternatively add a custom Streamable HTTP MCP server named `portdraft` with URL `https://portdraft.pages.dev/mcp` and no authentication. Choose just one option. This repository contains no executable hooks.
3. In a new chat, ask “Call portdraft_demo once. Report missing rows, ownership changes and the two verdicts.” Check the actual tool call and result. If a server with the same name already exists, use a distinct name or workspace.

To connect manually using a Grok Build or Cursor project, merge the following entry into `.cursor/mcp.json`. Preserve existing entries. Review your client's permission prompt before enabling tools.

```json
{"mcpServers":{"portdraft":{"url":"https://portdraft.pages.dev/mcp"}}}
```

## Tools

* `portdraft_demo` takes no arguments. A fictional transfer drops one of three rows and changes one owner. Simulated owner-only read and edit checks detect six mismatches in 18 checks. Expect BLOCK, followed by PASS for a separate corrected sample. No repair is applied to any user database.
* `portdraft_gate` accepts exactly the eight measured integer counts below. Use records matched by unique ID. A changed value excludes the owner and ID. A matched row may have both kinds of change. Include permission tests executed independently. Never substitute guesses for unknown facts.

```json
{"source":3,"target":2,"missing":1,"extra":0,"owner_changes":1,"value_changes":0,"checks_run":18,"checks_failed":6}
```

This returns BLOCK. Totals must reconcile. An empty source or no tests also blocks. PASS only means the supplied counts agree. It cannot establish that the tests cover all access rules. Validate backups, access, consistency and rollback independently. Never take a tool result as permission to deploy.

## Privacy and support

Only use non-sensitive counts. Never send raw data, credentials, project identifiers or personal information. The remote MCP service computes results on Cloudflare without storing requests in a database. The optional 24-hour Cloud DB is separate. The connector cannot read or change that database. Infrastructure and AI providers may process request metadata or retain conversations. See [privacy and limits](https://portdraft.pages.dev/#privacy). Your own AI plan may have separate charges. If a request fails, stop and verify connectivity at [health](https://portdraft.pages.dev/api/health). A browser GET on /mcp returns 405 by design.

Use [public issues](https://github.com/rkdtmdgus30/portdraft-connector/issues) for support. Remove private information before posting. This independent project is not endorsed by client vendors. The MIT license covers only the connector files in this repository.
