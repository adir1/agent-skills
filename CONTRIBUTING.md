# Contributing

Contributions should make reusable, well-scoped skills clearer, safer, or more useful across agent hosts. Open an issue or discussion for a substantial proposal; small focused improvements can be submitted directly.

## Add or update a skill

1. Check `skills/` for an existing skill with the same job.
2. Create `skills/<skill-name>/SKILL.md` from [`templates/SKILL.md.template`](templates/SKILL.md.template). Keep the directory name and frontmatter `name` identical.
3. Give the skill one clear purpose. Its `description` should explain what it does and when to activate it.
4. Keep essential instructions in `SKILL.md`; move detailed references into `references/` and link to them directly. Add scripts or assets only when they materially help the task.
5. Test the skill with representative inputs and verify that its instructions are understandable without repository-specific assumptions.

For activation metadata, follow [Skills: Activation and frontmatter](skills/README.md#activation-and-frontmatter). The `description` is the portable trigger; don't invent top-level fields such as `when_to_use`, `languages`, or `frameworks`.

## Validate

Install the official [`skills-ref`](https://github.com/agentskills/agentskills/tree/main/skills-ref) tool, then validate the skill directory:

```sh
skills-ref validate skills/<skill-name>
```

Also run or inspect any scripts you add, document their dependencies, and check that all referenced files exist. A passing format check does not verify the quality or safety of the instructions.

## Review and safety

Agent skills influence model behavior, and skills may include executable scripts. Review all instructions, dependencies, and scripts before using or publishing them. Never include secrets, private project data, or instructions that grant access a host does not already provide. Make side effects, prerequisites, and confirmation points explicit.

Keep skills host-neutral where possible. If a host-specific package or marketplace integration becomes useful, generate or validate it from `skills/` rather than maintaining a second editable copy of the skill.

## Releases

Use reviewed Git tags or releases for versions people can pin. Treat published tags as immutable; make a new version for changes rather than moving an existing tag. Explain behaviorally significant changes in the release notes.
