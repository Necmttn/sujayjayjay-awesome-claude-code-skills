<div align="center">

# ⚡ Awesome Claude Code Skills

A curated list of the best skills, plugins, hooks, slash commands, and agent orchestrators for [Claude Code](https://docs.anthropic.com/en/docs/claude-code).

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![Skills](https://img.shields.io/badge/skills-120+-blue?style=flat-square)
![Last Updated](https://img.shields.io/badge/updated-March%202026-green?style=flat-square)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)

**Unlike other lists that dump 1000+ links, this one is selectively curated. Every entry has been reviewed for quality, maintenance, and real-world usefulness.**

[Submit a Skill](#contributing) · [Request a Category](#contributing)

</div>

---

## Contents

- [🧠 Agent Skills](#-agent-skills)
  - [Full-Stack Development](#full-stack-development)
  - [Security & Code Auditing](#security--code-auditing)
  - [Scientific & Research](#scientific--research)
  - [DevOps & Infrastructure](#devops--infrastructure)
  - [Content & Writing](#content--writing)
  - [Domain-Specific](#domain-specific)
- [🔌 Plugins](#-plugins)
  - [Context & Memory](#context--memory)
  - [Orchestration & Multi-Agent](#orchestration--multi-agent)
  - [Monitoring & Status](#monitoring--status)
  - [IDE Integrations](#ide-integrations)
  - [Utility](#utility)
- [🪝 Hooks](#-hooks)
- [🔪 Slash Commands](#-slash-commands)
- [📚 Workflows & Knowledge Guides](#-workflows--knowledge-guides)
- [🏪 Marketplaces & Collections](#-marketplaces--collections)
- [📖 Official Resources](#-official-resources)
- [Contributing](#contributing)

---

## 🧠 Agent Skills

Agent skills are model-controlled configurations (files, scripts, resources) that enable Claude Code to perform specialized tasks requiring specific knowledge or capabilities.

### Full-Stack Development

| Skill | Stars | Description |
|-------|-------|-------------|
| [Everything Claude Code](https://github.com/affaan-m/everything-claude-code) | ![Stars](https://img.shields.io/github/stars/affaan-m/everything-claude-code?style=flat-square) | Performance optimization system with skills, instincts, memory, security. Works across Claude Code, Codex, Gemini CLI, Cursor. |
| [Superpowers](https://github.com/obra/superpowers) | ![Stars](https://img.shields.io/github/stars/obra/superpowers?style=flat-square) | Core competencies for software engineering — planning, reviewing, testing, debugging. Well-organized and adaptable. |
| [Compound Engineering Plugin](https://github.com/EveryInc/compound-engineering-plugin) | ![Stars](https://img.shields.io/github/stars/EveryInc/compound-engineering-plugin?style=flat-square) | Agents, skills, commands built around turning past mistakes into lessons. Pragmatic, well-designed. |
| [Claude Codex Settings](https://github.com/fcakyon/claude-codex-settings) | ![Stars](https://img.shields.io/github/stars/fcakyon/claude-codex-settings?style=flat-square) | Well-organized plugins for GitHub, Azure, MongoDB, Tavily, Playwright. Clear and not overly-opinionated. |
| [Fullstack Dev Skills](https://github.com/jeffallan/claude-skills) | ![Stars](https://img.shields.io/github/stars/jeffallan/claude-skills?style=flat-square) | 65 specialized skills covering full-stack development. Includes `/common-ground` command for surfacing hidden assumptions. |
| [Claude Code Agents](https://github.com/undeadlist/claude-code-agents) | ![Stars](https://img.shields.io/github/stars/undeadlist/claude-code-agents?style=flat-square) | E2E development workflow with parallel auditors, automated fix cycles, and browser-based QA. |
| [AgentSys](https://github.com/avifenesh/agentsys) | ![Stars](https://img.shields.io/github/stars/avifenesh/agentsys?style=flat-square) | Workflow automation — PR management, code cleanup, drift detection, multi-agent review. Thousands of tests. |
| [Context Engineering Kit](https://github.com/NeoLabHQ/context-engineering-kit) | ![Stars](https://img.shields.io/github/stars/NeoLabHQ/context-engineering-kit?style=flat-square) | Advanced context engineering techniques with minimal token footprint. |
| [TÂCHES Resources](https://github.com/glittercowboy/taches-cc-resources) | ![Stars](https://img.shields.io/github/stars/glittercowboy/taches-cc-resources?style=flat-square) | Balanced sub-agents, skills, and commands with strong meta-skills like skill-auditor and hook creation. |
| [GSD (Get Shit Done)](https://github.com/gsd-build/get-shit-done) | ![Stars](https://img.shields.io/github/stars/gsd-build/get-shit-done?style=flat-square) | Lightweight meta-prompting and spec-driven development system by TÂCHES. |

### Security & Code Auditing

| Skill | Stars | Description |
|-------|-------|-------------|
| [Trail of Bits Security Skills](https://github.com/trailofbits/skills) | ![Stars](https://img.shields.io/github/stars/trailofbits/skills?style=flat-square) | Professional security-focused skills — CodeQL, Semgrep, variant analysis, fix verification, differential review. |
| [Trail of Bits Curated](https://github.com/trailofbits/skills-curated) | ![Stars](https://img.shields.io/github/stars/trailofbits/skills-curated?style=flat-square) | Community-vetted Claude Code plugin marketplace by Trail of Bits. |
| [Parry](https://github.com/vaporif/parry) | ![Stars](https://img.shields.io/github/stars/vaporif/parry?style=flat-square) | Prompt injection scanner for Claude Code hooks. Scans inputs/outputs for injection attacks, secrets, exfiltration. |
| [Dippy](https://github.com/ldayton/Dippy) | ![Stars](https://img.shields.io/github/stars/ldayton/Dippy?style=flat-square) | Auto-approve safe bash commands via AST parsing, prompt for destructive ops. Works with Claude Code, Gemini CLI, Cursor. |

### Scientific & Research

| Skill | Stars | Description |
|-------|-------|-------------|
| [Claude Scientific Skills](https://github.com/K-Dense-AI/claude-scientific-skills) | ![Stars](https://img.shields.io/github/stars/K-Dense-AI/claude-scientific-skills?style=flat-square) | Ready-to-use skills for research, science, engineering, analysis, finance, writing. Remarkably thorough. |
| [Claude Mountaineering Skills](https://github.com/dreamiurg/claude-mountaineering-skills) | ![Stars](https://img.shields.io/github/stars/dreamiurg/claude-mountaineering-skills?style=flat-square) | Automates mountain route research — aggregates from 10+ sources with weather, avalanche, and trip reports. |
| [Equity Research Plugin](https://github.com/quant-sentiment-ai/claude-equity-research) | ![Stars](https://img.shields.io/github/stars/quant-sentiment-ai/claude-equity-research?style=flat-square) | Institutional-grade equity research directly from Claude Code. |

### DevOps & Infrastructure

| Skill | Stars | Description |
|-------|-------|-------------|
| [HashiCorp Agent Skills](https://github.com/hashicorp/agent-skills) | ![Stars](https://img.shields.io/github/stars/hashicorp/agent-skills?style=flat-square) | Official HashiCorp skills and plugins for Terraform, Vault, Consul, Nomad. |
| [cc-devops-skills](https://github.com/akin-ozer/cc-devops-skills) | ![Stars](https://img.shields.io/github/stars/akin-ozer/cc-devops-skills?style=flat-square) | Detailed DevOps skills — validations, generators, shell scripts for IaC on any platform. |
| [pg-aiguide](https://github.com/timescale/pg-aiguide) | ![Stars](https://img.shields.io/github/stars/timescale/pg-aiguide?style=flat-square) | MCP server + Claude plugin for Postgres skills and documentation. |
| [Golang Skills](https://github.com/samber/cc-skills-golang) | ![Stars](https://img.shields.io/github/stars/samber/cc-skills-golang?style=flat-square) | Collection of Golang agentic skills for Claude Code. |

### Content & Writing

| Skill | Stars | Description |
|-------|-------|-------------|
| [Book Factory](https://github.com/robertguss/claude-skills) | ![Stars](https://img.shields.io/github/stars/robertguss/claude-skills?style=flat-square) | Pipeline replicating traditional publishing infrastructure for nonfiction book creation. |
| [Web Assets Generator](https://github.com/alonw0/web-asset-generator) | ![Stars](https://img.shields.io/github/stars/alonw0/web-asset-generator?style=flat-square) | Generate favicons, PWA icons, social media meta images. Handles resizing, text-to-image, HTML meta tags. |
| [Blogging Platform](https://github.com/cloudartisan/cloudartisan.github.io) | ![Stars](https://img.shields.io/github/stars/cloudartisan/cloudartisan.github.io?style=flat-square) | Commands for publishing/maintaining a blog — posts, categories, media files. |

### Domain-Specific

| Skill | Stars | Description |
|-------|-------|-------------|
| [UI/UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | ![Stars](https://img.shields.io/github/stars/nextlevelbuilder/ui-ux-pro-max-skill?style=flat-square) | Design intelligence for building professional UI/UX across multiple platforms. |
| [MCP Unity](https://github.com/CoderGamester/mcp-unity) | ![Stars](https://img.shields.io/github/stars/CoderGamester/mcp-unity?style=flat-square) | MCP plugin to connect with Unity Editor — for Cursor, Claude Code, and other AI tools. |
| [Notion Plugin](https://github.com/makenotion/claude-code-notion-plugin) | ![Stars](https://img.shields.io/github/stars/makenotion/claude-code-notion-plugin?style=flat-square) | Connect Claude Code to Notion. Official from Notion. |
| [read-only-postgres](https://github.com/jawwadfirdousi/agent-skills) | ![Stars](https://img.shields.io/github/stars/jawwadfirdousi/agent-skills?style=flat-square) | Read-only PostgreSQL query skill with strict validation, timeouts, and row limits. |
| [E-commerce Skills](https://github.com/nexscope-ai/eCommerce-Skills) | ![Stars](https://img.shields.io/github/stars/nexscope-ai/eCommerce-Skills?style=flat-square) | Product research, marketing automation, supply chain optimization. |
| [Nano Banana 2](https://github.com/kingbootoshi/nano-banana-2-skill) | ![Stars](https://img.shields.io/github/stars/kingbootoshi/nano-banana-2-skill?style=flat-square) | AI image generation CLI powered by Gemini 3 Pro with green screen, reference images, style transfer. |

---

## 🔌 Plugins

### Context & Memory

| Plugin | Stars | Description |
|--------|-------|-------------|
| [claude-mem](https://github.com/thedotmack/claude-mem) | ![Stars](https://img.shields.io/github/stars/thedotmack/claude-mem?style=flat-square) | Auto-captures everything Claude does, compresses with AI, injects context into future sessions. |
| [Ars Contexta](https://github.com/agenticnotetaking/arscontexta) | ![Stars](https://img.shields.io/github/stars/agenticnotetaking/arscontexta?style=flat-square) | Generates individualized knowledge systems from conversations. |
| [Homunculus](https://github.com/humanplane/homunculus) | ![Stars](https://img.shields.io/github/stars/humanplane/homunculus?style=flat-square) | Watches how you work, learns patterns, and evolves itself to match your style. |
| [Claudian (Obsidian)](https://github.com/YishenTu/claudian) | ![Stars](https://img.shields.io/github/stars/YishenTu/claudian?style=flat-square) | Embeds Claude Code as an AI collaborator in your Obsidian vault. |

### Orchestration & Multi-Agent

| Plugin | Stars | Description |
|--------|-------|-------------|
| [Claude Octopus](https://github.com/nyldn/claude-octopus) | ![Stars](https://img.shields.io/github/stars/nyldn/claude-octopus?style=flat-square) | Multi-LLM orchestration — 8 providers (Codex, Gemini, Claude, Perplexity, OpenAI, and more). |
| [Cartographer](https://github.com/kingbootoshi/cartographer) | ![Stars](https://img.shields.io/github/stars/kingbootoshi/cartographer?style=flat-square) | Maps and documents codebases of any size using parallel AI subagents. |
| [Adversarial Spec](https://github.com/zscole/adversarial-spec) | ![Stars](https://img.shields.io/github/stars/zscole/adversarial-spec?style=flat-square) | Iteratively refines product specs by debating between multiple LLM personas. |
| [Smart Ralph](https://github.com/tzachbon/smart-ralph) | ![Stars](https://img.shields.io/github/stars/tzachbon/smart-ralph?style=flat-square) | Spec-driven development with smart compaction, combining Ralph Wiggum loop with intelligent context management. |
| [Ruflo](https://github.com/ruvnet/ruflo) | ![Stars](https://img.shields.io/github/stars/ruvnet/ruflo?style=flat-square) | Leading agent orchestration platform — multi-agent swarms, RAG, distributed swarm intelligence. |

### Monitoring & Status

| Plugin | Stars | Description |
|--------|-------|-------------|
| [Claude HUD](https://github.com/jarrodwatts/claude-hud) | ![Stars](https://img.shields.io/github/stars/jarrodwatts/claude-hud?style=flat-square) | Shows context usage, active tools, running agents, and cost tracking in real-time. |
| [Claude Dashboard](https://github.com/uppinote20/claude-dashboard) | ![Stars](https://img.shields.io/github/stars/uppinote20/claude-dashboard?style=flat-square) | Comprehensive status line with context usage, API rate limits, and cost tracking. |
| [Claude ESP](https://github.com/phiat/claude-esp) | ![Stars](https://img.shields.io/github/stars/phiat/claude-esp?style=flat-square) | Go-based TUI streaming Claude Code's hidden output (thinking, tool calls, subagents) to a separate terminal. |
| [Claude Notifications](https://github.com/777genius/claude-notifications-go) | ![Stars](https://img.shields.io/github/stars/777genius/claude-notifications-go?style=flat-square) | Cross-platform smart notifications — 6 types, click-to-focus, 1-line install. |

### IDE Integrations

| Plugin | Stars | Description |
|--------|-------|-------------|
| [IDEA Claude Code GUI](https://github.com/zhukunpenglinyutong/idea-claude-code-gui) | ![Stars](https://img.shields.io/github/stars/zhukunpenglinyutong/idea-claude-code-gui?style=flat-square) | JetBrains IDEA plugin for Claude Code GUI integration. |
| [CC Switch](https://github.com/farion1231/cc-switch) | ![Stars](https://img.shields.io/github/stars/farion1231/cc-switch?style=flat-square) | Cross-platform desktop tool for Claude Code, Codex, OpenCode, OpenClaw & Gemini CLI. |
| [OpenCode Claude Auth](https://github.com/griffinmartin/opencode-claude-auth) | ![Stars](https://img.shields.io/github/stars/griffinmartin/opencode-claude-auth?style=flat-square) | Use your existing Claude Code credentials in OpenCode — no separate login. |

### Utility

| Plugin | Stars | Description |
|--------|-------|-------------|
| [Call Me](https://github.com/ZeframLou/call-me) | ![Stars](https://img.shields.io/github/stars/ZeframLou/call-me?style=flat-square) | Minimal plugin that lets Claude Code call you on the phone when it needs attention. |
| [Claude TMUX](https://github.com/nielsgroen/claude-tmux) | ![Stars](https://img.shields.io/github/stars/nielsgroen/claude-tmux?style=flat-square) | Manage Claude Code within tmux — popup for all instances, quick switching, status monitoring. |
| [Serena](https://github.com/oraios/serena) | ![Stars](https://img.shields.io/github/stars/oraios/serena?style=flat-square) | Coding agent toolkit with semantic retrieval and editing (MCP server + integrations). |
| [Sudocode](https://github.com/sudocode-ai/sudocode) | ![Stars](https://img.shields.io/github/stars/sudocode-ai/sudocode?style=flat-square) | Lightweight agent orchestration dev tool. Lives in your repo, integrates with spec frameworks. |

---

## 🪝 Hooks

| Hook | Stars | Description |
|------|-------|-------------|
| [Claude Code Infrastructure Showcase](https://github.com/diet103/claude-code-infrastructure-showcase) | ![Stars](https://img.shields.io/github/stars/diet103/claude-code-infrastructure-showcase?style=flat-square) | Innovative approach using hooks for intelligent skill activation based on context. |
| [Parry](https://github.com/vaporif/parry) | ![Stars](https://img.shields.io/github/stars/vaporif/parry?style=flat-square) | Prompt injection scanner — detects attacks, secrets, and data exfiltration in tool inputs/outputs. |

---

## 🔪 Slash Commands

| Command Repo | Stars | Description |
|--------------|-------|-------------|
| [Claude Code Plugins Plus Skills](https://github.com/jeremylongshore/claude-code-plugins-plus-skills) | ![Stars](https://img.shields.io/github/stars/jeremylongshore/claude-code-plugins-plus-skills?style=flat-square) | 340 plugins + 1367 agent skills with CCPI package manager. |
| [Claude Code PM](https://github.com/automazeio/ccpm) | ![Stars](https://img.shields.io/github/stars/automazeio/ccpm?style=flat-square) | Project management workflow — numerous specialized agents, slash-commands, strong docs. |
| [Codex Skill](https://github.com/skills-directory/skill-codex) | ![Stars](https://img.shields.io/github/stars/skills-directory/skill-codex?style=flat-square) | Prompt Codex from Claude Code — infers model, reasoning effort, sandboxing from your prompt. |

---

## 📚 Workflows & Knowledge Guides

| Workflow | Stars | Description |
|----------|-------|-------------|
| [Claude Code Tips](https://github.com/ykdojo/claude-code-tips) | ![Stars](https://img.shields.io/github/stars/ykdojo/claude-code-tips?style=flat-square) | 45 tips for getting the most out of Claude Code, basics to advanced. |
| [AB Method](https://github.com/ayoubben18/ab-method) | ![Stars](https://img.shields.io/github/stars/ayoubben18/ab-method?style=flat-square) | Spec-driven workflow transforming large problems into focused, incremental missions using subagents. |
| [Agentic Workflow Patterns](https://github.com/ThibautMelen/agentic-workflow-patterns) | ![Stars](https://img.shields.io/github/stars/ThibautMelen/agentic-workflow-patterns?style=flat-square) | Comprehensive collection of agentic patterns from Anthropic docs with Mermaid diagrams. |
| [Claude Code Best Practice](https://github.com/shanraisshan/claude-code-best-practice) | ![Stars](https://img.shields.io/github/stars/shanraisshan/claude-code-best-practice?style=flat-square) | Practice made Claude perfect — best practices collection. |
| [Claude Code Docs Mirror](https://github.com/ericbuess/claude-code-docs) | ![Stars](https://img.shields.io/github/stars/ericbuess/claude-code-docs?style=flat-square) | Mirror of Anthropic documentation, updated every few hours. |
| [Claude Code Handbook](https://nikiforovall.blog/claude-code-rules/) | - | Best practices and techniques with distributable plugins. |
| [Learn Claude Code](https://github.com/shareAI-lab/learn-claude-code) | ![Stars](https://img.shields.io/github/stars/shareAI-lab/learn-claude-code?style=flat-square) | Build a nano Claude Code–like agent harness from scratch. |

---

## 🏪 Marketplaces & Collections

| Collection | Stars | Description |
|------------|-------|-------------|
| [awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | ![Stars](https://img.shields.io/github/stars/hesreallyhim/awesome-claude-code?style=flat-square) | The OG curated list — selectively curated with editorial reviews. 32K+ stars. |
| [Antigravity Awesome Skills](https://github.com/sickn33/antigravity-awesome-skills) | ![Stars](https://img.shields.io/github/stars/sickn33/antigravity-awesome-skills?style=flat-square) | 1,304+ installable skills for Claude Code, Cursor, Codex CLI, Gemini CLI, and more. |
| [Claude Plugins Official](https://github.com/anthropics/claude-plugins-official) | ![Stars](https://img.shields.io/github/stars/anthropics/claude-plugins-official?style=flat-square) | Official Anthropic-managed directory of high quality plugins. |
| [Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills) | ![Stars](https://img.shields.io/github/stars/VoltAgent/awesome-agent-skills?style=flat-square) | 1,000+ skills from official dev teams and community. Cross-platform compatible. |
| [Awesome Claude Code Subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) | ![Stars](https://img.shields.io/github/stars/VoltAgent/awesome-claude-code-subagents?style=flat-square) | 127+ specialized subagents covering a wide range of development use cases. |
| [Awesome Claude Plugins](https://github.com/ComposioHQ/awesome-claude-plugins) | ![Stars](https://img.shields.io/github/stars/ComposioHQ/awesome-claude-plugins?style=flat-square) | Curated list of plugins — commands, agents, hooks, MCP servers. |
| [BuildWithClaude](https://github.com/davepoon/buildwithclaude) | ![Stars](https://img.shields.io/github/stars/davepoon/buildwithclaude?style=flat-square) | Hub for Skills, Agents, Commands, Hooks, Plugins, and Marketplace collections. |
| [Claude Code Alirezarezvani](https://github.com/alirezarezvani/claude-skills) | ![Stars](https://img.shields.io/github/stars/alirezarezvani/claude-skills?style=flat-square) | 192+ skills & agent plugins compatible with 8+ coding agent platforms. |
| [N-Skills](https://github.com/numman-ali/n-skills) | ![Stars](https://img.shields.io/github/stars/numman-ali/n-skills?style=flat-square) | Curated plugin marketplace for Claude Code, Codex, and openskills. |

---

## 📖 Official Resources

- [Claude Code Documentation](https://docs.anthropic.com/en/docs/claude-code) — Official Anthropic docs
- [Claude Code GitHub](https://github.com/anthropics/claude-code) — Source repository
- [Claude Code Skills Spec](https://docs.anthropic.com/en/docs/claude-code/skills) — How to build skills
- [Claude Code Plugins Spec](https://docs.anthropic.com/en/docs/claude-code/plugins) — Plugin development guide
- [Claude Code Hooks Spec](https://docs.anthropic.com/en/docs/claude-code/hooks) — Hook development guide

---

## Contributing

Contributions welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first.

### Criteria for inclusion:
- **Quality:** Well-documented, maintained, actually works
- **Unique value:** Does something that isn't already covered
- **Active:** Updated within the last 3 months (exceptions for stable, complete tools)
- **Stars:** Generally 50+ stars, but exceptional new projects accepted

### How to submit:
1. Fork this repo
2. Add your skill to the appropriate category
3. Follow the existing format (Name, Stars badge, Description)
4. Submit a PR with a brief explanation

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
