# Repository Guidelines

## What this plugin holds

One skill, `skills/valet/SKILL.md`, and the four manifests that publish
it to Claude Code and Codex. The skill orients a coding agent on Valet
and points it at the CLI's help (`valet topics`, `valet help`) and the
MCP server's tool descriptions. It holds no command or tool reference:
those surfaces are current, and a copy here would drift. Write a fact
into a `valet topics` guide or a tool description, not into the skill.

`make lint-valet-skills` checks every `valet ...` command and flag the
skill names against `valet-cli/reference/commands.json`, and every MCP
tool name against `valet-api/reference/mcp-tools.json`. It also fails
when the plugin:

- carries a hook, at `hooks/hooks.json` or named in
  `.claude-plugin/plugin.json`. A hook runs on events the user did not
  ask Valet about.
- declares an MCP server in `mcp.json` or `.mcp.json`. A bundled server
  would sit beside the one the person added by hand, putting two copies
  of the same tools in front of the model.

The skill describes the organization's `governance` skill as
information: where requirements live and when to read them. It never
tells the model to obey another skill or that one wins over this one.

## CRITICAL: Bump the version with every content change

This directory mirrors verbatim to the public `valetdotdev/skills`
marketplace on merge, and Claude Code uses the plugin version as its
update cache key. A user who has the plugin installed receives new
content **only** when the version changes.

So any change to the skill or a manifest also bumps the version in
every manifest, which must always agree:

- `plugin.json`
- `.claude-plugin/plugin.json`
- `.claude-plugin/marketplace.json`
- `.agents/plugins/marketplace.json`

Changes to `README.md`, `AGENTS.md`, and `LICENSE` need no bump. The
two marketplaces must name the same plugin, version, and source, and
the root `plugin.json` name must match the marketplace plugin name, as
Codex requires. `make lint-valet-skills` enforces all of this. Run it
before pushing.

## CRITICAL: Never Commit Directly to Main

**NEVER commit directly to the main branch.** All changes must go through pull requests.

When asked to commit changes:
1. Create a new branch first: `git checkout -b $USER/<feature-name>` (e.g., `jkakar/new-skill`)
2. Commit your changes to that branch
3. Push the branch and open a pull request
4. Return the PR URL to the user

This applies to ALL changes, no matter how small. No exceptions.

## Commit & PR Guidelines
- Keep commits focused, rebase on main, and run checks before pushing.
- PRs should note intent, affected files, and user-visible updates.
- Open a PR ready for review, not as a draft. Every workflow that triggers on a pull
  request skips a draft, so a draft PR never produces the result you are waiting for.
