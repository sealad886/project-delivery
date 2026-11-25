# Repository instructions

## Required marketplace support

Every plugin in this repository must remain valid for **Codex, GitHub Copilot,
and Claude Code**. Apply this requirement to new plugins and to all changes to existing
plugins, including metadata, versions, skills, MCP servers, package contents,
catalog membership, and release automation. A change is not complete until all
three marketplaces validate.

An explicit user-requested Codex-only package may opt out of Copilot and Claude Code catalog
membership using root `plugin.json` extension `com.sealad886.marketplace` with
`clients: ["codex"]` and a nonblank `reason`. Worktree Activity uses this exception
because it requires native Codex identity. All catalog validators and portable
package checks still apply; omission never bypasses package validation. Other
packages retain three-client membership by default.

Read [CONTRIBUTING.md](CONTRIBUTING.md) and the owning plugin's guide before
editing. Extend the existing package and validation tools; do not create separate
client-specific copies of the same skills or runtime implementation.

## Catalogs and manifests

- `.agents/plugins/marketplace.json` is the canonical catalog for membership and
  package paths. Preserve Codex source declarations and intentional release pins
  unless changing them is part of the authorized task.
- `.github/plugin/marketplace.json` is the generated Copilot catalog. Regenerate
  it with `scripts/check_copilot_marketplace.py --write` after additions,
  removals, renames, version changes, or description changes. Do not maintain a
  divergent hand-edited catalog or weaken validation to hide drift.
- `.claude-plugin/marketplace.json` is the generated Claude Code catalog. Run
  `scripts/check_claude_marketplace.py --write` when membership or package metadata
  changes. Each included package ships `.claude-plugin/plugin.json`, synchronized
  with the common Codex and portable identity. Reuse the same `skills/` tree.
- Every package must ship root `plugin.json` using the Agent Plugins 1.0 schema
  and `.codex-plugin/plugin.json` for Codex. Keep common identity, version,
  description, author, homepage, repository, license, and keywords synchronized.
  Keep OpenAI presentation under `extensions.com.openai.interface` identical to
  the Codex overlay's `interface`; `shortDescription` must be at most 30 characters.
  Do not put legacy component-path or Codex-only fields at the portable
  manifest's top level.
- Keep shared skills in `skills/<skill-name>/SKILL.md`. Document client-specific
  tools and prerequisites honestly; marketplace validity does not imply that
  every host supplies the same UI, integrations, or runtime capabilities.

## MCP and distribution

- Packages with MCP servers must ship both the Codex `.mcp.json` declaration and
  portable root `mcp.json` using the Agent Plugins 1.0 MCP schema. Keep server
  names, commands, and entrypoints aligned. Use `stdio` and `${PLUGIN_ROOT}` paths
  in portable configurations; do not copy Codex-only `tool_timeout_sec` there.
- Claude manifests declare the same MCP servers inline with
  `${CLAUDE_PLUGIN_ROOT}` entrypoint paths, overriding their names from the
  default `.mcp.json`. Preserve the Codex and portable configurations; omit
  Codex-only timeout fields from the Claude manifest.
- Final distributions must retain root `plugin.json`, the applicable Codex and Claude
  overlays, all skills, both MCP configurations when applicable, and referenced assets,
  scripts, and supporting files. Update the existing distribution selector when
  introducing a new required resource; a valid source checkout is insufficient
  if the packaged plugin omits it.

## Required verification

Use the existing project Python environment. Before handing off a plugin change:

1. Regenerate the Copilot and Claude catalogs when their inputs changed, then run
   `scripts/check_marketplace.py .`, `scripts/check_copilot_marketplace.py .`,
   and `scripts/check_claude_marketplace.py .`.
2. Run `scripts/check_plugin.py plugins/<plugin-id> --layout source` and
   `scripts/check_distribution_bundle.py plugins/<plugin-id>` for every affected
   package. For shared packaging or catalog changes, check all catalog packages.
3. Run relevant regression tests and the owning plugin's checks from
   [CONTRIBUTING.md](CONTRIBUTING.md). Shared validator or packaging changes must
   include the marketplace, Copilot, Claude, manifest, and distribution regression suites.
   Disable Python bytecode writing during validation to avoid adding cache files
   to package source trees. Preserve any pre-existing ignored files; use clean
   temporary package copies when those files prevent distribution validation.
4. For changes to discovery, manifests, MCP declarations, or distribution layout,
   verify discovery and installation in all three clients with isolated test settings
   when available. Keep real user settings and credentials untouched. Report
   client versions, commands, results, and any unavailable client or omitted
   runtime checks; static validation alone is not proof of live installation.

Keep CI checking all three catalogs and portable components. Update installation,
contribution, and release documentation when the corresponding workflow changes.

## Issues and pull requests

Create and resolve issues to coordinate work across chats and teams. A pull
request can stand on its own where the contribution policy permits. Link and
resolve related issues when applicable. When creating a GitHub issue, set the
applicable available issue fields. When planning from an issue, review its fields,
description, and comments.

## MLX checks

Run checks and tests that import MLX in an authorized execution context with host
and Apple Silicon hardware access. Avoid sandboxes that block this access.

## Codanna

Run `codanna mcp -h` to find the indexed code and documentation search interface.
