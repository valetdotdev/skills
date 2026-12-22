---
name: valet
description: >
  Orient on Valet and learn to drive it from a coding agent, through the
  valet CLI or Valet's MCP server. Use when the person names Valet, or
  asks to deploy, publish, host, or share a site, app, agent, or skill
  on Valet, or to inspect one: its logs, builds, releases, or sessions.
license: MIT
compatibility: >
  Needs the valet CLI on macOS, Linux, or Windows, or a connection to
  Valet's MCP server.
---

# Valet

Valet hosts software an organization builds for itself. Everything you
make there is a **service** that belongs to an **organization**:

| Kind | What it is | Runs |
|---|---|---|
| Site | Static files at a URL | Nothing; Valet serves the files |
| App | Node.js, Python, or Go source with a `Procfile` | Valet builds it and runs its processes |
| Agent | A `SOUL.md` and the files around it | A model that wakes when a channel brings it work |
| Skill | A directory with a `SKILL.md` | Nothing; agents and people read it |

Services draw on a few shared pieces. A **connector** links a service
to another tool, such as a CRM, and holds the credential. A **channel**
brings work to an agent or app: a webhook, a schedule, Slack, email,
or Telegram. A **resource**, such as a database, Redis for caches and job queues, or
file storage, gives an app state.
**Environment variables** carry settings and secrets. Every publish
becomes a **release**, and an organization's **release policies** can
refuse one.

This skill does not hold Valet's reference. It says where the current
reference lives and what to check before you act. Both surfaces
describe themselves, and their words win over anything here.

## Before you act

These hold on either surface.

- **Find what exists first.** Change a service that exists before you
  make a new one, and read its source before you change it. A publish
  replaces every file.
- **Know which organization you are in.** A person can belong to
  several. Name the organization when you are unsure.
- **Read the organization's requirements before you publish.** Many
  organizations keep them in a skill named `governance`. Read it with
  `get_skill` over MCP, or `valet skills show governance --org <org>`.
  Release policies are what refuse a publish; the skill says what they
  expect and what the organization wants the person told.
- **Never handle a secret value.** Do not ask the person to paste one,
  and never put one on a command line you run: it stays in your
  transcript. The person enters it on a Valet request page, or runs
  `valet env set` in their own terminal. If they paste one anyway, use
  it nowhere and tell them to rotate it.
- **Publish only when asked.** Naming Valet chooses where; it does not
  ask you to publish.
- **Confirm before you destroy.** Destroying a service cannot be
  undone. Destroy only what you made for this work, or what the person
  names.
- **Verify the result.** Open the URL, follow an app's build, or read
  the logs before you report success.

## The CLI

The CLI documents itself, and its help matches the installed version.
Read these before your first command:

```sh
valet version                     # installed? if not, ask before installing
valet auth whoami --json          # who, which org, which linked service
valet topics overview             # what Valet is, which kind fits
valet topics scripting            # output, exit codes, prompts, waits
```

`valet topics` lists the other guides: getting started, deploying,
apps, agents, channels, connectors, env vars, and how a command picks
its org and service. Read a command's help, `valet help <command>`,
before its first use, and before you guess a flag. A refused command
names its next step; follow it rather than retry with other flags.

What catches agents out, each covered in `valet topics scripting`:

- A command acts on the directory's linked service and the default
  organization unless you pass `--org` and `--agent` or `--app`. Check
  `valet auth whoami --json` first.
- `--json` prints one object on stdout; status and errors go to
  stderr. A command exits 0 when it did what you asked and 1 when it
  did not.
- Without a terminal, a destroy refuses unless you pass `--yes`. Pass
  it only after the person confirms.
- `valet console` is interactive, and `valet logs -f` never returns.
  Use `valet run` and `valet logs`, which exit.
- `valet deploy` uploads every file in the directory, with no ignore
  file, and waits for builds, processes, and blocking policies.

To install the CLI, ask first, then run
`curl -fsSL https://valet.dev/install.sh | sh` on macOS or Linux, or
`irm https://valet.dev/install.ps1 | iex` in Windows PowerShell.

## The MCP server

The server sends instructions when you connect, and every tool
describes itself. Read them; they are current, and this skill does not
repeat them.

What the tool list does not show:

- **The order of work.** Discover with `list_services`, read with
  `get_source`, create with `create_service`, then publish with the
  tool for the kind.
- **Two ways to publish.** With a shell and Git, `create_push` gives a
  URL to push to, and the publish takes the push. Without them, the
  publish takes `files`, which carry text only and stay within the
  limits the tool states. Prefer Git when it works.
- **Requests for what only a person may do.** A tool that needs a
  secret or a sign-in returns a `request` with a link. Give the person
  the link, then call `get_request` until it is no longer `pending`.
- **Waiting.** A publish can report an evaluation; call
  `get_evaluation` until it decides. Follow an app's build with
  `get_build`.

The MCP server and the CLI sign in separately. `valet auth login` does
not connect the MCP tools.

## Choosing a surface

Use what is connected; both reach the same services. Only the CLI
opens an interactive console, streams logs, and sends one prompt with
`valet run`. Only the MCP server rolls back a release, with
`rollback_service`. If neither is available, ask the person to add
Valet's MCP server to their client (`https://api.valet.dev/mcp` on
Valet Cloud; `valet topics mcp` says how) or to let you install the
CLI.
