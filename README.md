<a id="readme-top"></a>

<h1 align="center">
  <img src="docs/images/banner.png" alt="Olano Agents. Start with an agent that has a job." width="100%">
</h1>

<div align="center">

**187 specialists and 20 teams for engineering, design, marketing, sales, support and more.**

[![License MIT](https://img.shields.io/badge/license-MIT-2b6cb0?labelColor=161614)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/olano-ai/olano-agents?style=flat&color=2b6cb0&labelColor=161614)](https://github.com/olano-ai/olano-agents/stargazers)
[![Clones](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Folano-ai%2Folano%2Fstats%2Folano-agents%2Fbadges%2Fclones.json&color=2b6cb0&labelColor=161614)](#clones)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-2b6cb0?labelColor=161614)](CONTRIBUTING.md)

[**Quick start**](#quick-start-with-olano) · [**Demo**](#watch-the-demo) · [**Pick an agent**](#pick-an-agent) · [**Pick a team**](#pick-a-team) · [**Other tools**](#use-with-other-tools) · [**Contribute**](#contributing)

</div>

Pick a role, connect the tools it needs and give it a task. These templates are made for
[Olano](https://github.com/olano-ai/olano), the open-source platform for running AI agents. Many also
work in Claude Code, Cursor, Gemini CLI and other tools.

This is Olano's fork of [The Agency](https://github.com/msitarzewski/agency-agents) by Michael
Sitarzewski and contributors. Olano adds installable configurations, teams and new specialists.

## Quick start with Olano

[Install Olano](https://github.com/olano-ai/olano#quick-start) and connect a model provider first.

**In the dashboard:** open **Agents** and create an agent from a template.

**From the command line:**

```bash
olano archetypes update --url https://github.com/olano-ai/olano-agents.git
olano archetypes install engineering-frontend-developer --as-name frontend
```

Choose the agent's model and tools in the dashboard, then open Chat and try:

> Build a responsive landing page for a local coffee shop. Include a menu, opening hours and a contact section.

<details>
<summary>Source checkout, Docker, model settings and the full list</summary>

- **Source checkout:** put `uv run` before each command.
- **Docker:** run the CLI in the container, for example
  `docker compose exec olano olano archetypes list`, from the folder with your compose file.
- **Every template:** `olano archetypes list`
- **Model:** pass `--model provider:model` when you install, or choose one in the dashboard.
  `default:turbo` and `default:pro` use your deployment's model settings.
- **Without `--url`:** the update tries Olano's public catalog first.

You can self-host without a paid Olano Cloud subscription.

</details>

## Watch the demo

Fetch the templates, install the Frontend Developer and give it a first task. You can also
[read the transcript](docs/images/README.md).

<p align="center">
  <a href="docs/images/install-agent.mp4"><img src="docs/images/install-agent.gif" width="704" alt="The Olano CLI fetches the templates and installs the Frontend Developer as an agent named frontend. The first task asks for a coffee shop landing page."></a><br>
  <a href="docs/images/install-agent.mp4"><b>Watch the install demo</b> (MP4, 14 seconds)</a>
</p>

## Pick an agent

| Task | Template |
| --- | --- |
| Build or improve a web interface | [Frontend Developer](engineering/engineering-frontend-developer.md) |
| Explain an unfamiliar codebase | [Codebase Onboarding Engineer](engineering/engineering-codebase-onboarding-engineer.md) |
| Review a code change | [Code Reviewer](engineering/engineering-code-reviewer.md) |
| Clarify a product's positioning and voice | [Brand Positioning Strategist](marketing/marketing-brand-positioning-strategist.md) |
| Create branded social graphics | [Social Asset Composer](design/design-social-asset-composer.md) |
| Write developer documentation | [Technical Writer](engineering/engineering-technical-writer.md) |

**[See every specialist and when to use it](docs/roster.md)**, or browse by area:
[engineering](engineering), [design](design), [marketing](marketing), [paid media](paid-media),
[sales](sales), [product](product), [project management](project-management), [testing](testing),
[support](support), [finance](finance), [game development](game-development),
[spatial computing](spatial-computing), [academic](academic) and [specialized roles](specialized).

## Pick a team

A team has a supervisor that hands parts of your task to specialists and brings the results together.

| Team | Useful for |
| --- | --- |
| [LionDev](teams/lionDev.json5) | Software development, code review, infrastructure and technical writing |
| [LionSocial](teams/lionSocial.json5) | Brand foundations, social posts, graphics and publishing after approval |
| [LionMarketing](teams/lionMarketing.json5) | Coordinating marketing specialists around a campaign |
| [LionDesign](teams/lionDesign.json5) | Coordinating design work across specialists |
| [LionProduct](teams/lionProduct.json5) | Product research, planning and prioritization |
| [LionQA](teams/lionQA.json5) | API testing, accessibility, performance and quality review |

[Browse all 20 teams](teams). Install one the same way:

```bash
olano archetypes install lionSocial --as-name social
```

> [!IMPORTANT]
> Installing a template does not connect accounts or grant access to them. Connect only the services
> the agent needs, and review its tools before it starts work.

## Use with other tools

The Markdown files work in many agent tools. The `.json5` files are only for Olano. Specialists that
name Olano tools need changes to work elsewhere.

For Claude Code:

```bash
git clone https://github.com/olano-ai/olano-agents.git
cd olano-agents
./scripts/install.sh --tool claude-code
```

Then ask: "Use Frontend Developer to help build this page."

Setup guides: [Claude Code](integrations/claude-code/README.md) ·
[GitHub Copilot](integrations/github-copilot/README.md) ·
[Antigravity](integrations/antigravity/README.md) ·
[Gemini CLI](integrations/gemini-cli/README.md) ·
[OpenCode](integrations/opencode/README.md) ·
[OpenClaw](integrations/openclaw/README.md) ·
[Cursor](integrations/cursor/README.md) ·
[Aider](integrations/aider/README.md) ·
[Windsurf](integrations/windsurf/README.md) ·
[Kimi Code](integrations/kimi/README.md) ·
[Qwen Code](integrations/qwen/README.md)

See the [integration overview](integrations/README.md) for formats and install locations.

## What is in a template?

| File | Purpose |
| --- | --- |
| `<category>/<agent>.md` | The specialist's role, instructions, workflow and expected outputs |
| `<category>/<agent>.json5` | The Olano configuration: prompt, model defaults, tools and settings |
| `teams/<team>.json5` | A supervisor, its specialists and the team's integrations |

Treat the instructions as a starting point and edit them for your own work.

## Star history

[![Star history chart](https://api.star-history.com/svg?repos=olano-ai/olano-agents&type=Date)](https://star-history.com/#olano-ai/olano-agents&Date)

## Clones

<img src="https://raw.githubusercontent.com/olano-ai/olano/stats/olano-agents/charts/traffic.svg" alt="Cumulative clones for olano-ai/olano-agents since the first recorded day">

## Contributing

<a href="CONTRIBUTING.md"><img src="docs/images/contribute.png" alt="Add a specialist. Start with one Markdown file." width="100%"></a>

Clearer instructions, new roles and better teams are all welcome, especially when a real task backs
them up. For a specialist inherited from The Agency, consider sending the fix
[upstream](https://github.com/msitarzewski/agency-agents) too.

[Contributing guide](CONTRIBUTING.md) · [Report a bug or request an agent](https://github.com/olano-ai/olano-agents/issues/new/choose) · [Security policy](SECURITY.md) · [Olano](https://github.com/olano-ai/olano) · [Olano Skills](https://github.com/olano-ai/skills)

## Attribution and license

Olano Agents is based on [The Agency](https://github.com/msitarzewski/agency-agents) by **Michael
Sitarzewski and contributors**, forked from commit `783f6a7`. Olano adds the `.json5` configurations,
`teams/`, the build and validation scripts, and new or adapted specialists for brand positioning,
Facebook, social publishing, social graphics and carousels.

Released under the [MIT License](LICENSE), with copyright notices for AgentLand Contributors and
Olano. Keep the license and notices when you copy or redistribute this work.

<p align="right"><a href="#readme-top">Back to top ↑</a></p>
