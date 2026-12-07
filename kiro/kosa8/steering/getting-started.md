# kosa8: getting started

## Connect

The first time a kosa8 tool is used, Kiro asks the person to sign in to kosa8 in
the browser. Never sign in, sign up, enter a card or buy anything for them.

## The usual loop

1. `sandbox_create`: pick a template from `templates_list`, a size such as `4x8`,
   and `ttl_s` with `on_timeout: "delete"` so it is removed if you stop. Pass `repo` to clone one of the
   person's GitHub repositories into it.
2. `sandbox_exec` as many times as needed. A command may run 90 s; for installs,
   builds and test suites use `background: true` and poll `sandbox_exec_status`.
3. `file_read`, `file_write` and `file_list` move files without a shell.
4. `preview_create` gives a port its own https URL to show the person.
5. `open_pull_request` sends changes in a cloned repo back as a draft pull request.
6. `sandbox_delete` when done, or `sandbox_sleep` to keep the state and free the compute.

Fan out: set up one sandbox, `snapshot_create`, then start copies from the
snapshot (or `sandbox_fork` for live copies). Guide:
https://docs.kosa8.com/guides/cloud-fan-out.md

## Refusals: relay them, never work around them

- Payment required, a plan limit or the spending cap: tell the person the message
  and the `upgrade_url` word for word, and stop until they act.
- `no_capacity` (503): wait the `Retry-After` seconds and try again.
- A policy refusal or an approval waiting: say what it says. Only a person
  approves, in the kosa8 app, CLI or Slack.
- Change a sandbox's network rules only when the person asked for it.

## Rules

- Say which sandbox you used, and delete what you made.
- Never put a secret value in a command, file or message. The person stores
  secrets (`kosa8 cloud secrets set NAME`, or the dashboard) and you refer to them
  by name.

Docs as markdown: https://docs.kosa8.com/llms.txt
