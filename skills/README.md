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
description: What the skill does and when an agent should use it, with precise triggers.
---
```

The `name` must match the directory name and use lowercase letters, numbers, and single hyphens. Keep the description useful for discovering the skill: state its task and when it applies. Keep the main instructions focused; move detailed material to `references/` and link to it with a relative path. The specification recommends keeping `SKILL.md` under 500 lines.

## Activation and frontmatter

The portable format requires `name` and `description`; its other standard frontmatter fields are optional `license`, `compatibility`, and `metadata`. `allowed-tools` is experimental and host support varies. The `description` is the primary portable activation signal: describe the skill's task or capabilities, when to use it, and precise triggers. Add language or framework keywords only when they help distinguish applicability, and include important non-use boundaries where possible.

Use body headings such as **When to use**, **Workflow**, and **Boundaries** for detailed guidance, but do not put essential activation triggers only in the body: hosts can match skills from metadata before loading their instructions. Use `compatibility` for real environment requirements such as required tools, runtimes, or network access—not simply a preferred language or framework. Custom `metadata` may carry extra tags, but hosts may ignore it, so do not depend on it for activation.

Do not add non-standard top-level fields such as `when_to_use`, `languages`, or `frameworks`. Host-specific mechanisms, such as Cursor's `paths` filters, are not portable Agent Skills metadata; keep them separate from the canonical skill.

Before proposing a new skill, check whether its job is distinct from existing ones. Do not add a directory here for a draft or example; use [`../templates/SKILL.md.template`](../templates/SKILL.md.template) outside the installable `skills/` tree.

See [CONTRIBUTING.md](../CONTRIBUTING.md) for validation and review guidance.
