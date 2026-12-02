# agent-skills

Portable, reusable AI agent skills in the open [Agent Skills format](https://agentskills.io/specification).

This repository is the canonical source for shared skills maintained by Adi Rabinovich. Skills live in `skills/<skill-name>/`; each skill is a self-contained directory centered on `SKILL.md`, with optional scripts, references, and assets. There are no published skills yet.

## Use a skill

Install only skills you have reviewed. GitHub CLI supports previewing before installation and pinning a specific release or commit:

```sh
gh skill preview adir1/agent-skills <skill-name>
gh skill install adir1/agent-skills <skill-name> \
  --agent github-copilot --scope user --pin <release-tag-or-commit>
```

`--scope user` makes the skill available across your projects. Use `--scope project` when you want the install in a repository and reviewed with that project's changes. Replace `github-copilot` with the host you use. This requires a published skill and a tag or commit to pin.

Another option is Vercel's multi-agent installer:

```sh
npx skills add adir1/agent-skills --skill <skill-name>
```

It installs into the current project by default; add `-g` for a user-level install. See [distribution guidance](docs/distribution.md) for update and reproducibility tradeoffs.

### Invoke a skill

After a skill is installed and available to your agent, you can explicitly select it using that host's syntax:

```text
GitHub Copilot CLI: Use the /<skill-name> skill to ...
Claude Code:        /<skill-name> ...  (plugin skills: /<plugin-name>:<skill-name>)
Codex CLI or IDE:   $<skill-name> ...  (or use /skills to select one)
```

These are host-specific invocation forms, not part of the Agent Skills specification; the skill must be installed and discovered by that host. The `description` remains important because hosts also use it to decide when to activate a skill automatically. See the official [Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills), [Claude Code](https://code.claude.com/docs/en/skills), and [Codex](https://developers.openai.com/codex/skills) skill guides.

## Repository layout

```text
skills/                  # Canonical, installable skills
  README.md              # How to add and validate skills
templates/
  SKILL.md.template      # Starting point; not an installable skill
docs/
  distribution.md        # Current sharing options and recommendations
CONTRIBUTING.md
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the skill structure, validation, and review expectations. Start from the neutral [skill template](templates/SKILL.md.template), then create a directory under `skills/` whose name matches the skill's `name` frontmatter.
For portable activation guidance, see [Skills](skills/README.md#activation-and-frontmatter).

## License

This repository is licensed under the [MIT License](LICENSE). Individual skills may include their own license metadata or terms where needed.
