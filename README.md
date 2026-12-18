# Boots Field Cards

**Boots On The Ground AI — Founder, AI Applied Software Engineer · 25 years experience building enterprise agentic AI systems**

[bootsagentai.com](https://bootsagentai.com)

One-page field cards, playbooks, and cheatsheets for building AI agents that survive production. Everything here is written to be used at the keyboard: plain English first, commands you can copy, and the judgment calls made explicit — what to build first, what to refuse, and how to prove it works before it ships.

The rule underneath all of it: **build the system that judges the agent, watches it, stops it, and hands it over — before you give the model tools.**

## Field cards

Dense one-pagers. Print them, pin them, peek at them mid-build.

| Card | What it covers |
|---|---|
| [Harness First](field-cards/harness-first-field-card.pdf) | The build order for a production agent: context → contracts → evals → traces → permissions → gate. Includes the 100-point ship gate and the automatic no-ship list. |
| [LLM Model Field Cards](field-cards/boots-llm-model-field-cards.pdf) | One page per model — pricing, context, strengths, watch-outs, and a "call it" selection rule for quick model choice. |
| Build It For Real *(in progress)* | One-page path to a small production-grade RAG service: local install, Codespaces, Modal, Docker, and the release sentence. |

## Playbooks

The four defensive-AI disciplines, as full documents.

| Playbook | Question it answers |
|---|---|
| [Evaluations](playbooks/01-evaluations.pdf) | How do you know it works — golden cases, rubrics, thresholds, regression gates in CI. |
| [Red-Teaming](playbooks/02-red-teaming.pdf) | How does it fail — threat models, adversarial cases, and what counts as a finding. |
| [Secure Deployment](playbooks/03-secure-deployment.pdf) | How do you ship it safely — scoped identity, permissions in code, kill switches, rollback. |
| [Governance](playbooks/04-governance.pdf) | Who owns it — registry, human approval gates, audit trail, NIST AI RMF mapping. |

## Cheatsheets

Everyday tools, transformed from dull references into readable one-pagers. Commands are carried over verbatim from their sources and verified; anything outdated is flagged on the sheet, never silently rewritten. Two pages beats cramming — no good content is cut to fit a page count.

- Claude Code — shortcuts, slash commands, MCP, config, workflows *(landing first)*
- Python · PostgreSQL · Git · .gitignore · Docker · Codex *(in progress)*
- Terminal daily drivers: env, find, ls, markdown, nano, npm, pnpm, cat, sudo, ssh, shell *(queued)*

## The method, in one paragraph

One workflow, one named owner. Write the failure list before the agent. Version the context, type the contracts, and set the eval threshold before the first prompt. Log every trace with a cost ceiling that stops, not warns. Least-privilege permissions enforced in code — never in a prompt. Human approval before anything irreversible, costly, or customer-facing. Then, and only then, the smallest agent that passes. Shadow, gate, rings — two clean weeks per stage before autonomy grows. Score evidence, not plans: "we plan to" = 0.

## About

I'm Damara Carlentine, founder of Boots On The Ground AI, LLC (Woman-Owned Small Business certified). 25 years building enterprise systems, most recently AI: I led backend technology for McHire, the conversational AI hiring platform used across 14,000 McDonald's restaurants (application time 20 minutes → 2), and built a production conversational AI teammate for quick-service restaurant managers as a solo operator — 107 merged PRs and 48 migrations in seven weeks, directing AI coding tools under written specs and human review before anything went live. Registered AWS Partner (APN) · Registered Tier 1 Partner, Claude Partner Network.

I direct agents 80/20 and own the judgment. This repo is the public shelf of how.

## License

Content is licensed under [CC BY 4.0](LICENSE) — use it, share it, build on it; keep the attribution attached.

---

*Boots On The Ground AI · [bootsagentai.com](https://bootsagentai.com)*
