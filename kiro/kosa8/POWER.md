---
name: "kosa8"
displayName: "Run agent code in sealed microVMs with kosa8"
description: "Post-quantum-ready cybersecurity infrastructure for AI agents. Run code, builds, tests and servers in sealed kosa8 Cloud microVMs: egress rules enforced on the host, secrets kept out of the sandbox, snapshots and forks, and a signed audit log."
keywords: ["kosa8", "sandbox", "microvm", "code execution", "security", "post-quantum", "isolation", "agents", "fork", "snapshot", "rl", "evals"]
author: "kosa8"
---

# kosa8 Power

## Overview

kosa8 is post-quantum-ready cybersecurity infrastructure for AI agents. Every agent is
sealed in its own microVM, and every action is verified and recorded. This power
connects Kiro to kosa8 Cloud's hosted MCP server, so the agent can run code you
did not write, unfamiliar installs, builds and test suites in a sandbox on
kosa8's hosts instead of on your machine.

Each sandbox has its own kernel and disk. Network rules are enforced on the host,
outside the VM. Secrets are stored by you and referred to by name. Every action
is written to a signed audit log. Files under `/workspace` persist between
commands.

**Use it for:**
- running untrusted or agent-written code before it touches your machine;
- builds, test suites, servers with a public preview URL;
- cloning one of your GitHub repositories, changing it, and opening a draft pull request;
- fanning a job out over many identical sandboxes (snapshot, then copies or live forks);
- RL and eval rollouts: fork a prepared base per episode, score, delete.

Site: https://kosa8.com · Docs: https://docs.kosa8.com · Pricing: https://kosa8.com/pricing/

## Available Steering Files

- **getting-started** - connect, the usual loop, and the rules the agent follows

## Available MCP Servers

### kosa8
**URL:** `https://api.kosa8.com/mcp` (Streamable HTTP)
**Authentication:** OAuth 2.1 in the browser the first time a tool is used, or a
kosa8 Cloud API key sent as `Authorization: Bearer <key>`.

Core tools: `sandbox_create`, `sandbox_exec`, `sandbox_exec_status`, `file_read`,
`file_write`, `file_list`, `preview_create`, `snapshot_create`, `sandbox_fork`,
`sandbox_sleep`, `sandbox_delete`, `sandbox_list`, `sandbox_get`, `templates_list`,
`usage_get`, `run`, `github_status`, `github_repos`, `open_pull_request`.
More toolsets (pipelines, browsers, bots) are listed by `kosa8_toolsets`.

## Account and pricing

New accounts start on Starter: free, no card, with $10 of one-time kosa8 Cloud
usage and no time limit. Paid plans start at $29 a month. Current prices:
https://kosa8.com/pricing.md

## Using an API key instead of OAuth

If your Kiro setup cannot complete the browser sign-in, create an API key in
https://app.kosa8.com and add a header to this power's server in Kiro's MCP
settings:

```json
{
  "mcpServers": {
    "kosa8": {
      "type": "http",
      "url": "https://api.kosa8.com/mcp",
      "headers": { "Authorization": "Bearer ${KOSA8_API_KEY}" }
    }
  }
}
```

Keep the key in your environment, never in a file you commit.

## Security

- SOC 2 Type II is in progress; the report is expected in January 2027.
- Security overview: https://kosa8.com/security/
