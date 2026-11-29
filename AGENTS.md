# Working in lirantal/skills

This repository publishes reusable Agent Skills and curated bundles installable with Microsoft's Agent Package Manager (APM). The [root README](README.md) covers installation and publishing. Follow [CONTRIBUTING.md](CONTRIBUTING.md) when opening a PR.

## Maintain an individual skill

- Start with `skills/<skill-name>/SKILL.md`. Keep the folder name and YAML frontmatter `name` aligned. Use the `description` to explain what the skill does and when an agent should use it.
- Keep the main workflow in `SKILL.md` and put supporting material in the same package. Use relative links so references, assets, or scripts work after installation. Follow any skill-specific validation in `SKILL.md` or its supporting files.
- When adding or renaming a skill, update the root README and check whether any bundle or catalog refers to it. Keep shared skills usable across projects by making project-specific assumptions explicit.

## Maintain a bundle

- Edit `bundles/<bundle-name>/apm.yml` to change bundle membership. Follow the neighboring manifests and list the source of each skill under `dependencies.apm`. Reference first-party skills as `lirantal/skills/skills/<skill-name>` and upstream skills by repository and skill path.
- Preserve existing `#<ref>` pins unless the change calls for updating them. Keep the [bundle catalog](bundles/README.md) in sync and reflect changes to bundle names or summaries in the root README.
- Check that each dependency resolves and each linked file exists. Use APM from a temporary consumer project with `--dry-run` to preview dependency resolution. A remote reference resolves from GitHub, so use a published branch or commit when validating an unmerged change.

## APM quick commands

Install APM with the [official quickstart](https://microsoft.github.io/apm/quickstart/). Run project-scoped commands from the project that will use the skill or bundle.

| Task | Command |
| --- | --- |
| Install one skill in a project | `apm install lirantal/skills/skills/<skill-name> --target codex` |
| Install one skill at user scope | `apm install -g --target codex lirantal/skills --skill <skill-name>` |
| Install a curated bundle in a project | `apm install lirantal/skills/bundles/<bundle-name> --target codex` |
| Restore the project's declared dependencies | `apm install` |

Replace the placeholders with directory names. Choose `codex`, `claude`, or `agent-skills` for the receiving agent or layout. For a shared consumer project, commit `apm.yml` and `apm.lock.yaml` and leave generated `apm_modules/` out of version control.
