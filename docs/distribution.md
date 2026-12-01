# Sharing and updating skills

**Research reviewed: 2026-12-01.** Skill hosts and distribution tools are changing quickly; check the linked primary documentation before adopting a workflow.

## Keep one canonical source

This repository uses the open Agent Skills format: `skills/<skill-name>/SKILL.md` with optional `scripts/`, `references/`, and `assets/`. Required `name` and `description` frontmatter make skills discoverable; concise core instructions and on-demand references support progressive disclosure. The specification was donated by Anthropic to the Agentic AI Foundation on **2026-10-22**.

For portability, keep `skills/` as the editable source of truth. If a host later needs plugins, marketplace metadata, or another package layout, generate or check those adapters from the canonical files instead of editing duplicate `SKILL.md` copies.

## Install and update

### GitHub CLI: recommended for reviewed, pinned installs

The GitHub CLI `gh skill` commands support search, preview, install, and update for multiple agent hosts. Preview a skill before installing it:

```sh
gh skill preview adir1/agent-skills <skill-name>
```

For a user-level installation available across repositories, choose the intended host and pin a reviewed tag or commit:

```sh
gh skill install adir1/agent-skills <skill-name> \
  --agent github-copilot --scope user --pin <release-tag-or-commit>
```

Use `--scope project` instead for a repository-local install that can be reviewed and updated alongside that project. A Git tag is convenient for human-readable releases; a commit SHA pins exact source. Review a new version before deliberately changing the pin. `gh skill` is in public preview and may change.

### Vercel Skills CLI: convenient multi-agent alternative

The [`skills` CLI](https://github.com/vercel-labs/skills) can install into a project or, with `-g`, at user scope:

```sh
npx skills add adir1/agent-skills --skill <skill-name>
npx skills add adir1/agent-skills --skill <skill-name> -g
```

Check its current command reference for source, host, and update options. The CLI currently labels dependency syncing and lockfile restore commands experimental; do not assume that those provide a stable, universal background sync mechanism.

### Manual or host-specific packaging

Copying a skill can work for a small setup, but it does not by itself provide update tracking. When a host benefits from a richer plugin or marketplace experience, add that package deliberately and keep it generated or checked against the canonical `skills/` content. GitHub's **2026-11-12** guide demonstrates this source-plus-packaging approach for multiple clients.

## Choose a sharing scope

- **Across your own repositories:** a user/global install is simplest. Review and update it deliberately.
- **Per repository or team:** commit a project-local install or otherwise pin the source to a reviewed tag/commit. This makes changes visible in the project and avoids every repository silently inheriting the newest instructions.
- **Open-source discovery:** keep skills in the public repository in the standard layout and publish immutable version tags/releases. Avoid making a Git submodule the default; consumers can choose their preferred installer without adopting this repository's Git history.

No installer makes skill content inherently safe. Skills can shape agent behavior and may include executable scripts; preview and inspect the instructions and scripts before use. A skill also cannot supply credentials, permissions, or tools absent from the host environment.

## Emerging option: MCP Skills

The MCP Skills extension provides a protocol for MCP servers to list and serve skills and supporting files. **SEP-2640 is Final**, but the official documentation says SDK and host support are still being implemented. Treat this as a future distribution option to revisit when the target clients support it, not a requirement for this repository's initial setup.

## Sources

- [Agent Skills specification](https://agentskills.io/specification) — format, directory conventions, and validation; accessed 2026-12-01.
- [Agent Skills donation to the Agentic AI Foundation](https://www.linuxfoundation.org/press/agentic-ai-foundation-announces-four-new-projects-agent-skills-open-responses-openenv-and-opensandbox) — announcement dated 2026-10-22.
- [GitHub CLI: `gh skill`](https://cli.github.com/manual/gh_skill) — current command reference.
- [Manage agent skills with GitHub CLI](https://github.blog/changelog/2026-04-16-manage-agent-skills-with-github-cli/) — published 2026-04-16; preview, host and scope selection, tags/commit pins, and provenance.
- [Vercel Skills CLI](https://github.com/vercel-labs/skills) and [skills.sh](https://skills.sh/) — installer and community discovery directory; accessed 2026-12-01.
- [Build once, run on any agent: A practical guide to agent skills](https://github.blog/ai-and-ml/github-copilot/build-once-run-on-any-agent-a-practical-guide-to-agent-skills/) — published 2026-11-12; canonical source and client packaging.
- [MCP Skills overview](https://modelcontextprotocol.io/extensions/skills/overview) — SEP-2640 status and implementation coverage; accessed 2026-12-01.
