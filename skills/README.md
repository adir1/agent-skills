# Skills

Add each installable skill as its own directory:

```text
skills/
  skill-name/
    SKILL.md
    scripts/       # optional executable helpers
    references/    # optional on-demand documentation
    assets/        # optional templates or other static files
```

`SKILL.md` is required and must start with YAML frontmatter containing:

```yaml
---
name: skill-name
description: What the skill does and when an agent should use it.
---
```

The `name` must match the directory name and use lowercase letters, numbers, and single hyphens. Keep the description useful for discovering the skill: state its task and when it applies. Keep the main instructions focused; move detailed material to `references/` and link to it with a relative path. The specification recommends keeping `SKILL.md` under 500 lines.

Before proposing a new skill, check whether its job is distinct from existing ones. Do not add a directory here for a draft or example; use [`../templates/SKILL.md.template`](../templates/SKILL.md.template) outside the installable `skills/` tree.

See [CONTRIBUTING.md](../CONTRIBUTING.md) for validation and review guidance.
