---
name: kosa8-cloud
description: Use kosa8 Cloud to run code, builds, tests, servers, fan-out jobs, GitHub pull requests and RL or eval rollouts in sealed microVMs on kosa8's hosts instead of on the user's machine. Use when the person has kosa8 Cloud (the kosa8-cloud MCP tools or a KOSA8_API_KEY), when the local kosa8 daemon is not available, or when the work needs many identical sandboxes, a public preview URL, or a repository cloned and changed in a sandbox.
---

# kosa8 Cloud: sealed sandboxes on kosa8's hosts

kosa8 is post-quantum cybersecurity infrastructure for AI agents. kosa8 Cloud runs
the same sealed microVMs as the local CLI on kosa8's hosts: each sandbox has its
own kernel and disk, network rules enforced on the host, and every action written
to a signed audit log. Files under `/workspace` persist between commands.

## Connect

This plugin adds the `kosa8-cloud` MCP server (`https://api.kosa8.com/mcp`). The
first time a tool is used, Claude Code asks the person to sign in to kosa8 in the
browser (OAuth). Never sign in, sign up, enter a card or buy anything for them.

New accounts start on Starter: free, no card, with $10 of one-time kosa8 Cloud usage
and no time limit. Paid plans start at $29 a month. Prices: https://kosa8.com/pricing.md

Without MCP, use the REST API with the person's `KOSA8_API_KEY` (they set it; never
ask them to paste it into the chat): base `https://api.kosa8.com`, bearer auth,
OpenAPI at `https://api.kosa8.com/openapi.json`.

## The usual loop

1. `sandbox_create` (pick a template from `templates_list`, a size such as `4x8`,
   and `ttl_s` with `on_timeout: "delete"` so it is removed if you stop). Pass `repo` to clone one of the
   person's GitHub repositories into it.
2. `sandbox_exec` as many times as needed. A command may run 90 s; for installs,
   builds and test suites use `background: true` and poll `sandbox_exec_status`.
3. `file_read`, `file_write`, `file_list` move files without a shell.
4. `preview_create` gives a port its own https URL to show the person.
5. `open_pull_request` sends changes in a cloned repo back as a draft pull request.
6. `sandbox_delete` when done, or `sandbox_sleep` to keep the state and free the
   compute.

Fan out: set up one sandbox, `snapshot_create`, then start copies from the snapshot
(or `sandbox_fork` for live copies). Shard the work by index, collect exit codes,
delete the copies. Guide: https://docs.kosa8.com/guides/cloud-fan-out.md

RL and evals: fork a prepared base per episode, run the policy's commands, write the
grader in only after the rollout, score on its exit code, delete the copies. Guide:
https://docs.kosa8.com/guides/py-rl-eval.md

## Refusals: relay them, never work around them

- Payment required, a plan limit or the spending cap: tell the person the message and
  the `upgrade_url` word for word, and stop until they act.
- `no_capacity` (503): wait the `Retry-After` seconds and try again; it is not a
  plan limit.
- A policy refusal or an approval waiting: say what it says. Only a person approves,
  in the kosa8 app, CLI or Slack; no tool here can.
- Change a sandbox's network rules only when the person asked for it.

## Rules

- Say which sandbox you used, and delete what you made: sandboxes use the plan's
  sandbox-hours.
- Never put a secret value in a command, file or message. The person stores secrets
  (`kosa8 cloud secrets set NAME`, or the dashboard) and you refer to them by name.

Docs as markdown: https://docs.kosa8.com/llms.txt
