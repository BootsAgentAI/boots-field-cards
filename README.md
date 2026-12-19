# Boots Field Cards

<a href="https://bootsagentai.github.io/boots-field-cards/"><img src="assets/site-preview.png" alt="Interactive field map of the Boots library, with the agent harness in build order" width="100%"></a>

**[Explore the interactive field map →](https://bootsagentai.github.io/boots-field-cards/)**

Boots On The Ground AI — Founder, AI Applied Software Engineer · 25 years experience building enterprise agentic AI systems

[bootsagentai.com](https://bootsagentai.com)

One-page field cards, playbooks, and cheatsheets for building AI agents that survive production. Everything here is written to be used at the keyboard: plain English first, commands you can copy, and the judgment calls made explicit — what to build first, what to refuse, and how to prove it works before it ships.

The rule underneath all of it: **build the system that judges the agent, watches it, stops it, and hands it over — before you give the model tools.**

## Start here

- **Hiring for agent work?** [Defensible Agent Playbook](playbooks/06-defensible-agent-playbook.pdf), then [Evaluations](playbooks/01-evaluations.pdf) and [Red-Teaming](playbooks/02-red-teaming.pdf).
- **Building now?** [Harness-First Agents](cheatsheets/10b-Harness-First-Agents.md) and [RAG Service](cheatsheets/18b-RAG-services.md).

## Playbooks

Full documents.

| Playbook | What it answers |
| --- | --- |
| [Evaluations](playbooks/01-evaluations.pdf) | How do you know it works: golden cases, rubrics, thresholds, regression gates in CI. |
| [Red-Teaming](playbooks/02-red-teaming.pdf) | How does it fail: threat models, adversarial cases, what counts as a finding. |
| [Secure Deployment](playbooks/03-secure-deployment.pdf) | How do you ship it safely: scoped identity, permissions in code, kill switches, rollback. |
| [Governance](playbooks/04-governance.pdf) | Who owns it: registry, human approval gates, audit trail, NIST AI RMF mapping. |
| [Boots On The Ground AI Playbook](playbooks/05-boots-on-the-ground-ai-playbook.pdf) | Build a small production-grade RAG service locally, in a cloud sandbox, and in containers. |
| [The Defensible Agent](playbooks/06-defensible-agent-playbook.pdf) | Audit trail, scoped tool calls, a working kill switch, a human gate before anything irreversible. |
| [Defensive AI Tool Landscape](playbooks/07-defensive-ai-tool-landscape-map.pdf) | Which platforms cover evaluations, red-teaming and secure deployment. |
| [Healthcare Implementation Plan](playbooks/08-healthcare-client-implementation-plan.pdf) | Discovery to production for a compliance-first healthcare scenario. |
| [Own Your AI](playbooks/09-own-your-ai-playbook.pdf) | The open-source route to AI you control. |
| [Production-Grade RAG and Agents](playbooks/10-production-grade-rag-agent-ebook.pdf) | From small prototype to dependable platform, with release gates. |
| [Python Superpowers](playbooks/12-python-superpowers.pdf) | The hands-on-keyboard Python skills AI engineers use daily. |
| [Claude Model Field Cards](playbooks/13-claude-models-playbook.pdf) | One page per model: pricing, strengths, watch-outs, when to call it. |
| [Harness First (one page)](playbooks/14-harness-first-playbook.pdf) | The build order: context, contracts, evals, traces, permissions, gate. |

**Architecture:** [Agentic Systems Architecture](architecture/Agentic_Systems_Architecture.pdf)

## Field cards and cheatsheets

Read the card on GitHub, or print the PDF. Commands are carried over verbatim from their sources; anything outdated is flagged on the sheet, never silently rewritten.

### AI agents, security and governance

| Card | What it covers | Print |
| --- | --- | --- |
| [Harness-First Agents](cheatsheets/10b-Harness-First-Agents.md) | What to build before you give an agent tools. | [PDF](cheatsheets/10a-Harness-First-Agents-cheatsheet.pdf) |
| [AI Red-Teaming](cheatsheets/01b-AI-Red-Teaming.md) | Scope, threat model, attack, measure, fix. | [PDF](cheatsheets/01a-AI-Red-Teaming-cheatsheet.pdf) |
| [Enterprise AI Governance](cheatsheets/07b-Enterprise-AI-Governance.md) | Register, risk-tier, map obligations, link evidence, audit. | [PDF](cheatsheets/07a-Enterprise-AI-Governance-cheatsheet.pdf) |
| [RAG Service](cheatsheets/18b-RAG-services.md) | A small RAG service: embed, search, answer with sources. | [PDF](cheatsheets/18a-RAG-services-cheatsheet.pdf) |
| [LangGraph CLI](cheatsheets/11b-Langgraph-cli.md) | langgraph.json, local dev, build, deploy, logs. | [PDF](cheatsheets/11a-Langgraph-cli-cheatsheet.pdf) |
| [Claude Agents](cheatsheets/02b-Claude-Agents.md) | Where an agent fits, what enables it, how big a task to give it. | [PDF](cheatsheets/02a-Claude-Agents-cheatsheet.pdf) |

### Coding agents

| Card | What it covers | Print |
| --- | --- | --- |
| [Claude Code](cheatsheets/03b-Claude-Code.md) | Sessions, tools, permissions, review, ship. | [PDF](cheatsheets/03a-Claude-Code-cheatsheet.pdf) |
| [Claude Desktop Updates](cheatsheets/04b-Claude-Desktop-Updates.md) | What changed Nov 5 to Dec 10, 2026. | [PDF](cheatsheets/04a-Claude-Desktop-Updates-cheatsheet.pdf) |
| [Codex CLI](cheatsheets/05b-Codex-CLI.md) | Sign in, resume, permissions, review, exec and MCP. | [PDF](cheatsheets/05a-Codex-CLI-cheatsheet.pdf) |

### Daily tools

| Card | What it covers | Print |
| --- | --- | --- |
| [Git](cheatsheets/09b-git.md) | Repositories, branches, remotes. | [PDF](cheatsheets/09a-git-cheatsheet.pdf) |
| [Docker](cheatsheets/06b-Docker.md) | Containers, images, volumes, networks, Compose. | [PDF](cheatsheets/06a-Docker-cheatsheet.pdf) |
| [Python](cheatsheets/17b-Python.md) | Python 3 syntax essentials. | [PDF](cheatsheets/17a-Python-cheatsheet.pdf) |
| [pip](cheatsheets/14b-pip.md) | Install, pin, inspect, remove. | [PDF](cheatsheets/14a-pip-cheatsheet.pdf) |
| [pnpm](cheatsheets/15b-pnpm.md) | Install, run, filter, workspaces, store. | [PDF](cheatsheets/15a-pnpm-cheatsheet.pdf) |
| [PostgreSQL](cheatsheets/16b-PostgreSQL.md) | Connections, roles, privileges, backups. | [PDF](cheatsheets/16a-PostgreSQL-cheatsheet.pdf) |
| [Nginx](cheatsheets/13b-Nginx.md) | Server blocks, proxy headers, TLS. | [PDF](cheatsheets/13a-Nginx-boots-cheatsheet.pdf) |
| [SSH Config](cheatsheets/19b-ssh-config.md) | Per-host settings and how to check them. | [PDF](cheatsheets/19a-ssh-config-cheatsheet.pdf) |
| [sudo](cheatsheets/20b-sudo.md) | Privileges, sudoers rules, audit. | [PDF](cheatsheets/20a-sudo-cheatsheet.pdf) |
| [env](cheatsheets/08b-env.md) | Inspect and override environment variables. | [PDF](cheatsheets/08a-env-cheatsheet.pdf) |
| [wget](cheatsheets/21b-wget.md) | Download, resume, mirror. | [PDF](cheatsheets/21a-wget-cheatsheet.pdf) |
| [Zsh Terminal](cheatsheets/23b-zsh-terminal.md) | Aliases, shortcuts, PATH setup. | [PDF](cheatsheets/23a-zsh-terminal-cheatsheet.pdf) |
| Apple Terminal | macOS system, files, network and package commands. | [PDF](cheatsheets/22a-Apple-Terminal-cheatsheet.pdf) |
| [Markdown](cheatsheets/12b-Markdown.md) | README and docs syntax. | [PDF](cheatsheets/12a-Markdown-cheatsheet.pdf) |

## The method, in one paragraph

One workflow, one named owner. Write the failure list before the agent. Version the context, type the contracts, and set the eval threshold before the first prompt. Log every trace with a cost ceiling that stops, not warns. Least-privilege permissions enforced in code — never in a prompt. Human approval before anything irreversible, costly, or customer-facing. Then, and only then, the smallest agent that passes. Shadow, gate, rings — two clean weeks per stage before autonomy grows. Score evidence, not plans: "we plan to" = 0.

## About

I'm Damara Carlentine, founder of Boots On The Ground AI, LLC (Woman-Owned Small Business certified). 25 years building enterprise systems, most recently AI: I led backend technology for McHire, the conversational AI hiring platform used across 14,000 McDonald's restaurants (application time 20 minutes → 2), and built a production conversational AI teammate for quick-service restaurant managers as a solo operator — 107 merged PRs and 48 migrations in seven weeks, directing AI coding tools under written specs and human review before anything went live. Registered AWS Partner (APN) · Registered Tier 1 Partner, Claude Partner Network.

I direct agents 80/20 and own the judgment. This repo is the public shelf of how.

## License

Content is licensed under [CC BY 4.0](LICENSE). Use it, share it, build on it, and credit Damara Carlentine, Boots On The Ground AI ([bootsagentai.com](https://bootsagentai.com)).

---

*Boots On The Ground AI · [bootsagentai.com](https://bootsagentai.com)*
