# AI Governance

> FIELD CARD / AI RISK & EVIDENCE

**Boots On The Ground AI** — Founder, AI Applied Software Engineer · 25 years experience building enterprise agentic AI systems

Turn AI risk from an argument into an answer: keep the registry entry, risk assessment, and audit report ready to hand over, one block at a time.

**Register > Risk-Tier > Map Obligations > Link Evidence > Audit > Qualify Vendors > Monitor**

## 1 · Why Governance — What It Is

- `$492M` — Projected enterprise AI-governance spend in 2026 (Gartner); 90% of enterprises have governance funding allocated (Schellman 2026).
- `60% of Fortune 100` — Expected to appoint AI governance heads in 2026 (Forrester).
- `€15M / 3%` — Maximum EU AI Act fine now enforceable: up to €15M or 3% of global turnover for GPAI providers, since Aug 2, 2026.
- `Registry` — Know every AI system, model, dataset, and agent operated: what it is, what it does, who owns it, data touched, risk tier.
- `Risk management` — Assess and treat AI risk on a repeatable methodology; NIST AI RMF is the US standard.
- `Regulatory mapping` — Show how each system maps to applicable obligations: EU AI Act, ISO 42001, NIST AI RMF, sector rules.
- `Oversight` — Human accountability: who approved deployment, who signs off high-risk use cases, escalation path when something goes wrong.
- `Governance asks` — Do we have control of our AI? Produces registry, policies, accountability for board, executives, buyers.
- `Compliance asks` — Do we meet the obligations? Produces mapped obligations, filings, certifications for regulators and auditors.
- `Risk management asks` — What could go wrong, and what are we doing about it? Produces risk assessments, treatment plans, residual risk for operators and security.

> If it isn't in the registry, it isn't governed. Shadow AI — the unregistered Copilot deployment, the side-project agent with production data access — is the first finding in nearly every AI audit. Nobody buys “we take AI risk seriously”; they buy the registry entry, risk assessment, and audit report.

## 2 · AI Registry: System of Record

1. **Identity** — System name, version, owner, business purpose.
2. **Composition** — Models used with provenance, datasets, RAG corpora, tools agents can call.
3. **Data** — What data it touches, classification level, tenant isolation design.
4. **Risk tier** — Mapped to your risk framework and regulatory tiers: EU AI Act risk levels; NIST AI RMF risk characterization.
5. **Evidence links** — Eval results, red-team findings, deployment controls, incident history.
6. **Lifecycle state** — Proposed, in assessment, approved, deployed, monitored, retired. Zombie models nobody owns are an audit finding waiting to happen.
7. **Agent registry (2026 addition)** — Agents have tools, identities, autonomy levels. Register what the agent can do, what it can reach, autonomy tier approved for; ServiceNow AI Control Tower and Credo AI treat this as first-class.

> Evidence-linking principle: an eval score with no registry entry is a number in a spreadsheet; a red-team finding with no linked system is a rumor. Link everything to the system of record.

## 3 · Risk Management: NIST AI RMF

1. **Govern** — Culture, roles, accountability. Who owns AI risk? What are the policies? Where the governance head sits.
2. **Map** — Context and categorization. What is the system, who does it affect, what are the risks? The registry feeds this function.
3. **Measure** — Analysis and evaluation: evals, benchmarks, red-teaming, metrics that quantify risk.
4. **Manage** — Prioritization and response: treatment plans, residual risk acceptance, monitoring, deployment controls, operating cadence.
5. **Profiles** — Tailor the RMF to a use case or sector. NIST AI 600-1, the Generative AI profile, is the deployment-risk profile most teams start from.
6. **Methodology + proof** — NIST AI RMF tells you how to manage risk; ISO 42001 gives the certificate a procurement officer can file. Run the methodology, certify the system.
7. **OWASP taxonomies** — OWASP LLM Top 10 (2025) and Agentic Top 10 (Dec 2025) are risk taxonomies feeding the registry.

> Common mistake: RMF as a compliance checklist. 2026 pattern: RMF as methodology, ISO 42001 as certifiable proof. NIST AI RMF 1.0 is voluntary, but the go-to reference for federal agencies and US enterprises.

## 4 · Regulatory Mapping

- `EU AI Act — Aug 2, 2026` — Commission gained investigation and fine powers for GPAI providers, up to €15M or 3% of global turnover. Article 50 transparency enforceable; national authorities have full market-surveillance powers.
- `Annex III — Dec 2, 2027` — High-risk obligations delayed to Dec 2, 2027 (Digital Omnibus, July 2026). Start high-risk conformity work during the delay window.
- `EU practical meaning` — Risk-tier every system: prohibited / high-risk / limited-risk / minimal. Map GPAI obligations if you build on or provide foundation models.
- `ISO/IEC 42001` — Certifiable AI management system standard, moving from differentiator to table stakes in financial services, healthcare, and public-sector procurement.
- `NIST AI RMF` — Voluntary, methodology-first, language federal agencies speak. RMF-to-42001 pairing is the standard US enterprise posture.
- `EU AI Act: document / prove` — Technical documentation, transparency notices; conformity assessment (high-risk), GPAI evaluations.
- `ISO 42001: scope / document / prove` — AI management system scope; policies, risk assessments, objectives; third-party certification audit.
- `NIST AI RMF: risk-tier / document / prove` — Risk characterization per system; Govern / Map / Measure / Manage artifacts; internal attestation, maps to 42001 controls.

> Mapping-once rule: map each control once, reference it everywhere. Credo AI and Saidot automate one control library auto-mapped to EU AI Act, NIST AI RMF, and ISO 42001. Manual triple-mapping in spreadsheets is how governance programs die of boredom.

## 5 · Audit Readiness

- `What AI systems do you operate?` — Produce the registry.
- `How do you know they work?` — Eval results, golden datasets, CI gates.
- `How do you know they're safe?` — Red-team findings, severity tracking, remediation records.
- `How are they protected in production?` — Guardrail config, interception policies, provenance records.
- `Who approved deployment?` — Approval records, risk acceptance sign-offs.
- `What happens when something goes wrong?` — Incident-response runbook, tabletop records, incident timelines.
- `Continuous monitoring` — 2026 expectation: point-in-time evidence decays. Monitaur's model is continuous validation against objectives; the audit never really ends, it just gets sampled.
- `AI factsheets` — One-page per-system summary: purpose, data, eval summary, risk tier, approvals — what board, buyer, and auditor actually read.

> An audit tests evidence, not intentions. Build the pipeline from evidence to package before the audit letter arrives: a federal buyer wants the factsheet, risk assessment, and certification, not the eval harness.

## 6 · Vendor & Model Qualification

1. **Inherit the risk** — Third-party models, APIs, datasets, and agent frameworks all need qualification — everything you buy, borrow, or build on.
2. **Vendor portal / intake** — Same questionnaire for every AI vendor: data handling, model provenance, eval evidence, incident history, subprocessors. Credo AI's vendor portal is the template.
3. **Model qualification** — What model, what version, signed by whom — and eval evidence for your use case on your golden set, not vendor marketing benchmarks.
4. **Contract terms** — Data-use rights, retention, no-train-on-your-data clauses, breach notification, audit rights. EU GPAI downstream obligations make this contractual.
5. **Ongoing monitoring** — Model version changes, terms-of-service changes, and acquisitions all re-trigger qualification.

> For a WOSB competing as subcontractor or vendor, qualification discipline differentiates: primes and agencies push risk down the supply chain, and the qualified small vendor wins over the brilliant-but-unvetted one.

## 7 · Winning Tools — Where Each Fits

- `Gartner MQ (June 2026)` — Inaugural Magic Quadrant for AI Governance Platforms formally recognized the category.
- `IBM watsonx.governance` — Enterprise governance, MQ Leader. Model lifecycle oversight, regulatory compliance reporting, AI FactSheets; sovereign agentic-AI deployments (Yotta / India).
- `ServiceNow AI Control Tower` — Agent governance in IT workflows, MQ Leader. Agent discovery, policy approval, compliance; Sept 2026 “Australia” release to active enforcement; 100B+ workflows/year distribution.
- `Monitaur` — Independent AI assurance. MQ Visionary; Forrester Wave Q3 2025 Strong Performer; risk assessment, objective validation, continuous monitoring; Tokio Marine, Milliman alliance.
- `Credo AI` — Registry + risk center + vendor portal. MQ Visionary; regulation automation mapped to EU AI Act / NIST AI RMF / ISO 42001; $41.3M raised.
- `ModelOp` — Government traction, system of record. MQ Visionary; Enterprise AI Command Center; Carahsoft Master Government Aggregator (Sept 9, 2026) — NASA SEWP V, ITES-SW2, OMNIA Partners.
- `Holistic AI` — Independent audit roots, risk and compliance depth. Sole MQ Challenger; highest-ranked in Critical Capabilities for AI Risk & Compliance; NYC Local Law 144 audit roots.
- `OneTrust AI Governance` — Fortune 500 privacy-adjacent governance. MQ Visionary; “trusted by over half of the Fortune 500.”
- `Saidot` — Graph-based governance, public sector. MQ Niche Player; expert-curated control library auto-mapping to EU AI Act; Scottish Government, Deloitte.

> Selection: on ServiceNow, start with AI Control Tower — distribution beats features. Standalone: Credo AI or IBM watsonx.governance. Regulated/audit-heavy: add Monitaur or Holistic AI. Government selling: ModelOp via Carahsoft vehicles (SEWP V, ITES-SW2). Buy regulation-mapping automation; don't build it in spreadsheets.

## 8 · AI Action Plan Strategy

- `America's AI Action Plan (July 2025)` — 3 pillars, 24 subsections, 103 actions — the federal demand signal. Governance turns requirements into procurement language.
- `Pillar I: eval ecosystem (39–43)` — NIST / CAISI is writing the federal playbook for AI evaluations; evaluation and red-teaming plus registry-and-evidence packaging is the methodology agencies will be required to buy.
- `Pillar I: government adoption (44–49)` — GSA AI procurement toolbox and CAIO Council: get into the toolbox catalog; align factsheets and risk assessments to CAIO requirements.
- `ISO 42001 procurement lever` — As 42001 moves to table stakes in public-sector procurement, certification or certification-readiness becomes a bid filter.
- `1 · Eval-as-a-service (39–43)` — As NIST's agency eval guidelines land, pitch independent evaluation and red-teaming of agency AI pilots: WOSB set-aside eligible, fixed-scope, own systems as reference testbed; registry + evidence packaging is delivery format.
- `2 · Municipal readiness (action 14)` — Fixed-scope assessment — data inventory, tenant-isolation design, compliance mapping — for state IT or municipal CIO; low-friction front door to platform licensing.
- `3 · Multi-agency bundling` — One architecture to NSF + DOL + USDA + SBA mandates as reusable proposal pattern; factsheets, risk assessments, 42001-readiness are cross-agency currency.
- `4 · GSA toolbox (action 46)` — Monitor the catalog, register offerings; uniform procurement lowers the entry barrier for small vendors.
- `5 · Certification-readiness service` — ISO 42001 readiness assessments for small vendors and agencies: the gap between “we do RMF” and “we can pass the audit” is a service business.

> Weekly rule: map one Action Plan action to one pitch asset. Example given: action 46 — GSA AI procurement toolbox → the registered-offerings checklist.

## 9 · Common Pitfalls

- `Spreadsheet registry` — A registry nobody updates is a liability with a filename. Without automated discovery, it is fiction within a quarter.
- `Governing models, ignoring agents` — A registry that can't describe an agent's tools, identity, and autonomy tier can't govern the 2026 estate.
- `Triple-mapping by hand` — EU AI Act, NIST AI RMF, and ISO 42001 mapped separately in three spreadsheets. Map once, reference everywhere — buy the automation.
- `Evidence without packaging` — Proof exists; nobody packaged it into factsheets and risk assessments. The audit asks for the package, not the harness.
- `Point-in-time compliance` — A certification from eighteen months ago with no continuous monitoring. Auditors now expect monitoring, not just the certificate.
- `Vendor risk as a checkbox` — One-time questionnaire, never re-triggered. Versions change, vendors get acquired, terms change — re-qualify on trigger events.
- `Governance without teeth` — Policies nobody enforces, approvals nobody needs. ServiceNow hiding unapproved MCP servers is the template: enforcement, not flagging.
- `Tool before operating model` — Buying a platform before deciding who owns AI risk, risk tiers, and what “approved” means. RMF first, platform second.

## 10 · Leader's Operating Cadence

- `Every new system / model version` — Register or update the entry; risk-tier it; link eval and red-team evidence before deployment approval.
- `Continuously` — Automated discovery for shadow AI; continuous monitoring against risk objectives; vendor change alerts.
- `Monthly` — Registry hygiene review — retire zombie systems; re-check agent tool surfaces against approvals.
- `Quarterly` — Risk assessment refresh per NIST AI RMF; regulatory mapping update (EU AI Act timelines, new guidance); factsheet refresh for high-risk systems.
- `Annually` — Full governance program review; ISO 42001 surveillance / renewal cycle; board-level AI risk report.
- `After any incident` — Incident review to registry update, risk reassessment, control update; add the lesson to the vendor questionnaire.

> “Governance isn't the brakes on AI — it's the dashboard. You go faster when you can see the road.”

_Coverage: Trimmed to fit one page: duplicate key-reference listings and repeated framework summaries were condensed, tool traction details and selection guidance were compressed, and cross-references were dropped. Kept the registry fields, RMF functions, regulatory dates and tiers, audit evidence, vendor checks, tool fits, strategy moves, pitfalls, and cadence._

---

**Damara Carlentine, Founder of Boots On The Ground AI, LLC** · [bootsagentai.com](https://bootsagentai.com)

A one-page AI governance reference covering the registry, NIST AI RMF, EU AI Act and ISO 42001 mapping, audit evidence, vendor qualification, tools, and operating cadence for proving AI risk is controlled.

v1.0 · Dec 19, 2026