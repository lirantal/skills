# Agent skill bundles

Each bundle is an [Agent Package Manager (APM)](https://microsoft.github.io/apm/quickstart/) package that installs a group of related skills into your project. Its `apm.yml` lists the upstream sources and any pinned revisions.

| Bundle | Skills |
| --- | --- |
| [`frontend-design`](frontend-design/apm.yml) | [`frontend-design`](https://github.com/anthropics/skills/tree/main/skills/frontend-design), [`make-interfaces-feel-better`](https://github.com/jakubkrehel/make-interfaces-feel-better) |
| [`seo`](seo/apm.yml) | [`lirantal-seo`](../skills/lirantal-seo/SKILL.md), [`seo`](https://github.com/addyosmani/web-quality-skills), [`ai-seo`](https://github.com/coreyhaines31/marketingskills), [`programmatic-seo`](https://github.com/coreyhaines31/marketingskills), [`modern-web-guidance`](https://github.com/GoogleChrome/modern-web-guidance) |
| [`writing`](writing/apm.yml) | [`writing-style-explainer`](../skills/writing-style-explainer/SKILL.md), [`humanizer`](https://github.com/blader/humanizer), [`audit-ai-writing`](https://github.com/jxnl/dots) |

## Install a bundle

Install APM using its [quickstart](https://microsoft.github.io/apm/quickstart/) and run `apm --version`. From the root of the project where your agent will use the skills, run the command for each bundle you want.

```sh
apm install lirantal/skills/bundles/frontend-design --target codex
apm install lirantal/skills/bundles/seo --target codex
apm install lirantal/skills/bundles/writing --target codex
```

Use `--target claude` for Claude Code or `--target agent-skills` for the shared Agent Skills layout. Add `--dry-run` to preview dependency resolution before installing.

Commit your project's `apm.yml` and `apm.lock.yaml` to share the setup. Collaborators can restore the skills with `apm install` from the project root. Leave the generated `apm_modules/` directory out of version control.

For individual skills and user-scope installs, see the [repository README](../README.md#install-skills-globally).
