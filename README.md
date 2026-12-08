# kosa8 plugin for Claude Code

![kosa8](logo.png)

**[kosa8](https://kosa8.com): Post-quantum cybersecurity infrastructure for AI agents.**

Give Claude a sealed machine to work in. This plugin connects Claude Code to
[kosa8](https://kosa8.com), Post-quantum cybersecurity infrastructure for AI agents: every agent
gets its own sealed machine, a real microVM with its own kernel, not a
container sharing the host's kernel.

With the plugin enabled, Claude can:

- run untrusted or agent-written code in a sealed microVM that sees one folder
  (the workspace) and nothing else on the host;
- work behind a closed network, where only hosts on an allow-list you write are
  reachable and anything else gets a refused connection;
- use API keys without holding them: an egress broker on the host injects them
  on the way out, and the sandbox holds only a placeholder;
- checkpoint the whole running machine, memory and processes, in about 0.7
  seconds before a risky step, and rewind it, still running, in about a second
  when something goes wrong;
- fork a running machine into live copies to try approaches in parallel and
  keep the one that works;
- wait for one or two named human approvers on risky actions (the two-person
  rule), with every action written to a hash-chained, tamper-evident audit log.

The plugin has four parts:

- **An MCP server** (`.mcp.json`) that starts `kosa8 mcp serve` through
  `scripts/kosa8-mcp` as a local stdio process.
- **A skill** (`skills/kosa8-sandbox`) that tells Claude when to reach for a
  sandbox and how to use checkpoints, rewind, fork, egress allow-lists and
  approvals safely.
- **Commands:** `/kosa8:status`, `/kosa8:sandbox <task>`, `/kosa8:checkpoint`,
  `/kosa8:rewind` (asks before rewinding) and `/kosa8:explore` (try several
  commands in parallel forks).
- **Agents:** `sandbox-runner` runs untrusted or generated code in a sealed
  microVM and reports what it did; `fork-explorer` compares approaches in
  parallel forks of one running sandbox.

## Prerequisites

- Claude Code.
- kosa8 installed on the same machine, with `kosa8` on your `PATH`. kosa8 runs
  on Apple-chip Macs and x86-64 Linux, and on Windows through WSL2 (preview).
  Install it from [kosa8.com/download](https://kosa8.com/download/).
  Releases are signed and notarised. Check the install with `kosa8 version`.
- The kosa8 daemon running. The plugin is a thin launcher: the sandboxes are
  microVMs run by `kosa8d` on your machine, so nothing works until it is up.

### Before you start: install kosa8 and start the daemon

The plugin does not install kosa8 and cannot run without it. On a new
machine:

```sh
# 1. Install kosa8 (macOS on Apple silicon, x86-64 Linux, or WSL2)
#    from https://kosa8.com/download/, then check it:
kosa8 version

# 2. Start the daemon that runs the microVMs:
kosa8 daemon start

# 3. Confirm both halves are up:
kosa8 version          # prints "kosa8 daemon <version> (up Ns)"
kosa8 mcp tools        # lists the tools this plugin exposes
```

If `kosa8 version` reports `kosa8 daemon: not running`, run
`kosa8 daemon start` again. The MCP server starts without the daemon, but
every sandbox tool then answers `cannot reach kosa8d`.

Agents installing this server for a user can follow
[llms-install.md](llms-install.md).

## Install

In Claude Code, add this repository as a marketplace and install the plugin:

```
/plugin marketplace add kosa8ai/kosa8-claude-plugin
/plugin install kosa8@kosa8
```

Or from your shell:

```sh
claude plugin marketplace add kosa8ai/kosa8-claude-plugin
claude plugin install kosa8@kosa8
```

Restart Claude Code (or run `/reload-plugins`). Run `/mcp` to confirm the
`kosa8` server is connected, and ask Claude to "check kosa8 status".

### kosa8 Cloud (no local install needed)

The plugin also adds the `kosa8-cloud` server, kosa8 Cloud's hosted MCP at
`https://api.kosa8.com/mcp`. Run `/mcp`, choose `kosa8-cloud` and sign in to
kosa8 in your browser (OAuth). New accounts start on Starter: free, no card,
with $10 of one-time Cloud usage. The `kosa8-cloud` skill tells Claude when and
how to use it: sandboxes on kosa8's hosts, GitHub repos and draft pull requests,
preview URLs, fan-out and RL rollouts. If you only want local sandboxes, leave
it signed out: it can do nothing until you sign in.

### Post-quantum readiness scan

`/kosa8-pq-scan owner/name [endpoint ...]` scans a GitHub repository for
quantum-vulnerable cryptography on kosa8 Cloud (the `kosa8-pq-scan` skill and
the `pqc` toolset: `pqc_scan`, `pqc_job`, `pqc_posture`, `pqc_attest`,
`pqc_verify`). kosa8's deterministic scanner checks the code in a fresh sandbox,
optionally probes your endpoints for hybrid X25519MLKEM768, and Claude explains
each finding with its file and line. The signed report is a self-assessment,
not a certification. For help planning a migration, book a
[post-quantum readiness review](https://kosa8.com/post-quantum-migration/).
The plugin's server URL asks for the `pqc` toolset
(`https://api.kosa8.com/mcp?toolsets=pqc`).

### Sharing host folders

By default, agents cannot share any host directory into a sandbox. To let them
share a project folder, start the server with `--allow-mount DIR` (read-only)
or `--allow-mount DIR:rw`. You can do that by adding your own MCP server entry,
for example in a project's `.mcp.json`:

```json
{
  "mcpServers": {
    "kosa8-workspace": {
      "command": "kosa8",
      "args": ["mcp", "serve", "--allow-mount", "/Users/you/code/api:rw"]
    }
  }
}
```

### Network and keys

Network access for a sandbox is set when it is created. To give a sandbox
access to one API and nothing else, create it from your terminal:

```sh
kosa8 sandbox create sealed --egress-allow api.anthropic.com
```

## Tools

`kosa8 mcp serve` exposes these tools (as reported by `kosa8 mcp tools` in
kosa8 0.5.0):

| Tool | What it does |
| --- | --- |
| `kosa8_status` | Check whether the kosa8 daemon is running and report its version |
| `sandbox_create` | Boot an isolated microVM sandbox with its own kernel and container engine |
| `sandbox_list` | List sandboxes, including which parent each fork came from |
| `sandbox_run` | Run a container inside a sandbox's private engine, isolated from the host |
| `sandbox_pull` | Pull an image into a sandbox's private engine |
| `sandbox_checkpoint` | Save a restore point, including memory and running processes |
| `sandbox_checkpoint_list` | List a sandbox's restore points |
| `sandbox_rewind` | Put a sandbox back to a checkpoint, with processes resumed |
| `sandbox_fork` | Fork a running sandbox into N independent copies |
| `sandbox_explore` | Best-of-N: fork once per candidate command, run them concurrently, keep the winner |
| `sandbox_snapshot` | Capture a sandbox's full state as a snapshot |
| `sandbox_stop` | Stop a sandbox without deleting it |
| `sandbox_start` | Start a stopped sandbox from its own disk |
| `sandbox_delete` | Stop and delete a sandbox and its VM |
| `snapshot_list` | List saved sandbox snapshots |
| `snapshot_restore` | Boot a sandbox from a snapshot, resuming its processes |
| `snapshot_rm` | Delete a snapshot |
| `container_run` | Run a container to completion and return its output |
| `container_exec` | Run a command inside a running container |
| `container_list` | List containers |
| `container_logs` | Fetch a container's output |
| `container_stats` | Report CPU, memory and pid usage for a container |
| `container_stop` | Stop a running container |
| `image_build` | Build an image from a Dockerfile in a host directory |
| `image_list` | List images |
| `image_pull` | Pull an image from a registry |
| `network_create` | Create an isolated bridge network |
| `network_list` | List container networks |
| `volume_create` | Create a named volume |
| `volume_list` | List named volumes |

Run `kosa8 mcp tools` to see the list for your installed version.

## What this plugin runs

The plugin's only executable is `scripts/kosa8-mcp`, a short shell script that
finds the kosa8 already installed on your machine and runs `kosa8 mcp serve`.
It downloads and installs nothing. The plugin itself sends no data anywhere,
contacts no server and reads no credentials.

## Other MCP clients

The same server is published to the
[official MCP Registry](https://registry.modelcontextprotocol.io) as
`io.github.kosa8ai/kosa8` (see `server.json`). It is distributed as an MCP
bundle, `kosa8-mcp.mcpb`, attached to each
[GitHub release](https://github.com/kosa8ai/kosa8-claude-plugin/releases): a
manifest and the same short launcher as `scripts/kosa8-mcp`. It does not download
or install anything, so install kosa8 first.

Any MCP client that can start a stdio server can also run `kosa8 mcp serve`
directly.

### kosa8 Cloud (remote, nothing to install)

To run sandboxes on kosa8 Cloud instead of your own machine, point any MCP
client that speaks Streamable HTTP at the hosted server, with a kosa8 Cloud API
key (make one at https://app.kosa8.com/app#keys):

```json
{
  "mcpServers": {
    "kosa8-cloud": {
      "type": "streamableHttp",
      "url": "https://api.kosa8.com/mcp",
      "headers": { "Authorization": "Bearer k8c_live_..." }
    }
  }
}
```

The server's public description, with every tool, is at
https://api.kosa8.com/.well-known/mcp/server-card.json.

#### Your GitHub repos

Once an admin connects GitHub to kosa8 Cloud (once, at
https://app.kosa8.com/auth/github/connect) and picks the repos kosa8 may use,
the hosted server can work on them:

| Tool | What it does |
| --- | --- |
| `github_repos` | List or search the repos your organization's GitHub connection can see |
| `sandbox_create` with `repo` | Start a sandbox from a repo: `"owner/name"`, `"owner/name@ref"` or `{ "name", "ref", "path" }`, cloned into `/workspace/<name>` |
| `open_pull_request` | Commit the sandbox's changes, push a branch and open a pull request (`sandbox_id`, optional `title`, `body`) |

kosa8 makes a GitHub token for that one repo and that one operation, valid for
at most an hour. The token never enters the sandbox, and every use is in the
audit log. See https://docs.kosa8.com/guides/cloud-github/.

### GitHub Copilot and other Agent Plugins clients

The repository root is also an [Agent Plugins](https://agent-plugins.org) 1.0.0
plugin: `plugin.json`, `mcp.json` (the hosted kosa8 Cloud server) and the skills
under `skills/`.

### Kiro

The repository root is a Kiro power in the Agent Plugins format: `plugin.json`,
`mcp.json` (the hosted kosa8 Cloud server, OAuth sign-in), the skills under
`skills/`, and `dev.kiro/` (`INSTRUCTIONS.md` and a getting-started steering
file). In Kiro, open the Powers panel, choose **Add Custom Power**, then
**Import power from GitHub**, and give it
`https://github.com/kosa8ai/kosa8-claude-plugin`.

[`kiro/kosa8`](kiro/kosa8) keeps the older `POWER.md` format for Kiro versions
that need it.

## Privacy

The kosa8 MCP server runs locally and talks to the kosa8 daemon on the same
machine. Under the [kosa8 privacy policy](https://kosa8.com/privacy/), the tool
calls your agent makes, their arguments and their results stay on your machine
and never reach kosa8. The policy lists everything the kosa8 software sends and
when, including licence checks for paid licences, and how to turn all outbound
calls off with `KOSA8_OFFLINE=1`.

The hosted kosa8 Cloud server (`https://api.kosa8.com/mcp`, used by the Kiro
power, the Copilot plugin and the `kosa8-cloud` skill) is different: your
sandboxes run on kosa8's servers, and section 03 of the policy lists what kosa8
holds for kosa8 Cloud and for how long.

Full policy: https://kosa8.com/privacy/

## Pricing

The plugin files in this repository are free and MIT licensed. kosa8 accounts
start on Starter: free, no card, with $10 of one-time kosa8 Cloud usage and no
time limit. Paid plans start at $29 a month. See https://kosa8.com/pricing/.

## Support and contact

- Email: contact@kosa8.com
- Issues: https://github.com/kosa8ai/kosa8-claude-plugin/issues
- Website: https://kosa8.com

## License

The files in this repository are released under the [MIT License](LICENSE).
The license covers only the files in this repository (the Claude Code plugin:
its manifest, marketplace file, MCP configuration, skill, commands, agents,
launcher, README and logo). It does not cover the kosa8 software itself, which
is commercial software distributed separately under its own terms.
