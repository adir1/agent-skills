# agent-skills

Portable, reusable AI agent skills in the open [Agent Skills format](https://agentskills.io/specification).

This repository is the canonical source for shared skills maintained by Adi Rabinovich. Skills live in `skills/<skill-name>/`; each skill is a self-contained directory centered on `SKILL.md`, with optional scripts, references, and assets. There are no published skills yet.

## Use a skill

Install only skills you have reviewed. GitHub CLI supports previewing before installation and pinning a specific release or commit:

```sh
gh skill preview adir1/agent-skills skill-name
gh skill install adir1/agent-skills skill-name --agent github-copilot --scope user --pin v1.0.0
gh skill install adir1/agent-skills skill-name --agent claude-code --scope user --pin v1.0.0
```

Replace `skill-name` and `v1.0.0` with an available skill and a reviewed release tag or commit; this repository does not have published skills yet. `--scope user` installs for your account so the skill is available across projects. Use `--scope project` instead to install into the current repository, where you can review and commit the files. See the [`gh skill install` reference](https://cli.github.com/manual/gh_skill_install) for details.

Another option is Vercel's multi-agent installer:

```sh
npx skills add adir1/agent-skills --skill skill-name
```

It installs into the current project by default; add `-g` for a user-level install. See [distribution guidance](docs/distribution.md) for update and reproducibility tradeoffs.

### Invoke a skill

After a skill is installed and available to your agent, you can explicitly select it using that host's syntax:

```text
GitHub Copilot CLI: Use the /skill-name skill to ...
VS Code chat:       Type /, select /skill-name from the picker, then add your task
Claude Code:        /skill-name ...  (plugin skills: /plugin-name:skill-name ...)
```

These invocation forms are host-specific, not part of the Agent Skills specification, and only work when the skill is installed and discovered by that host. In VS Code, type `/` and choose an available skill from the picker; Copilot CLI uses the slash-prefixed skill name in your prompt. Claude Code uses `/skill-name`, or `/plugin-name:skill-name` for a plugin skill. The `description` remains important for automatic selection. See the official guides for [Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills), [VS Code](https://code.visualstudio.com/docs/agent-customization/agent-skills), and [Claude Code](https://code.claude.com/docs/en/skills).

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
