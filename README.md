# Valet Skills

The [Valet](https://valet.dev) skill for Claude Code, Codex, and other
coding agents. It says what Valet is and how to learn its CLI and MCP
server from the tools themselves.

> **This repository is a generated mirror.** The source of truth lives in Valet's `ark` monorepo under `valet-skills/`, and changes are synced here automatically on merge. Please don't open PRs against this repo — reach us at [support@valet.dev](mailto:support@valet.dev).

## The skill

One skill, `valet`, in `skills/valet/SKILL.md`. It covers:

- what Valet is: sites, apps, agents, and skills, and what they use;
- what to check before acting on either surface;
- how to learn the CLI from `valet topics` and `valet help`;
- what the MCP tool list does not show, such as the order of work and
  how a person enters a secret.

It holds no command or tool reference. The CLI's help and the MCP
server's tool descriptions are current; the skill points to them.

## Install

The skill works with the `valet` CLI, Valet's MCP server, or both. It
declares no MCP server. Add the server to your client yourself:

```
claude mcp add --transport http valet https://api.valet.dev/mcp
```

### As a plugin

Claude Code:

```
/plugin marketplace add valetdotdev/skills
/plugin install valet@valet
```

Codex reads `.agents/plugins/marketplace.json`:

```
codex plugin marketplace add valetdotdev/skills
codex plugin add valet@valet
```

### As a skill only

Any agent that reads [`npx skills`](https://github.com/vercel-labs/skills):

```
npx skills add valetdotdev/skills --skill valet -g
```

Pick the plugin or the skill, not both: Codex loads skills from
`~/.agents/skills/` and from installed plugins, so both put two copies
of the skill in front of the model.

## Update

- Claude Code: `/plugin marketplace update valet`
- Codex: `codex plugin marketplace upgrade valet`
- Skill only: run the `npx skills add` command again.

## Docs

- [CLI reference](https://www.valet.dev/docs/cli)
- [MCP server](https://www.valet.dev/docs/mcp)

## Support

[support@valet.dev](mailto:support@valet.dev)
