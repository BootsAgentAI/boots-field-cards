# AI Red-Teaming

> FIELD CARD / AI SECURITY

**Boots On The Ground AI** — Founder, AI Applied Software Engineer · 25 years experience building enterprise agentic AI systems

Peek mid-campaign: scope it, attack it in layers, measure by family, and turn every fix into a permanent regression case.

**Scope > Threat model > Plan attacks > Single-turn probes > Multi-turn campaigns > Tool & data layers > Measure & remediate**

## Why It Matters · What It Is

- `Definition` — Authorized adversarial testing of your own AI systems: human, automated, or both play attacker against models, prompts, agents, and surrounding infrastructure to make the system fail in ways that matter.
- `Not a classic pentest` — Pentest asks 'can you get in?'; red-team asks once something goes wrong — hostile prompt, poisoned document, misbehaving tool — what does the system actually do?
- `Question` — Evaluations: Does it work? Red-teaming: Does it survive?
- `Inputs` — Evaluations: representative, golden-set cases. Red-teaming: adversarial, designed to break it.
- `Mindset` — Evaluations: measure quality. Red-teaming: find the worst case.
- `Cadence` — Evaluations: every change, CI gates. Red-teaming: every change + continuous campaigns.
- `Output` — Evaluations: scores, regressions. Red-teaming: findings with severity, remediations.
- `87%` — Of organizations deploying LLM applications have done no formal adversarial security testing (Gartner 2026).
- `73.9%` — Projected CAGR for AI cybersecurity spend 2024–2029 — more than double overall AI spend growth (Gartner).
- `89%` — Of AI agent pilots never reach production (Gartner 2026); red-teaming decides whether a pilot is production-safe, not just demo-ready.

> Leader's line: Evals prove the system works as intended. Red-teaming proves it doesn't work as the attacker intends. You need both. Authorization boundary: defensive work on systems you own or are contracted to test, with written authorization and defined scope — finding and fixing your own vulnerabilities.

## Attack Surface · Frameworks

- `LLM01 Prompt injection` — Direct and indirect injection bypass controls.
- `LLM02 Sensitive information disclosure` — The model leaks PII, secrets, or proprietary data.
- `LLM03 Supply chain` — Poisoned models, datasets, or plugins enter the build.
- `LLM04 Data and model poisoning` — Training / fine-tuning data can be corrupted.
- `LLM05 Improper output handling` — Model output executes unsafely downstream.
- `LLM06 Excessive agency` — The agent takes actions beyond its mandate.
- `LLM07 System prompt leakage` — The system prompt can be extracted.
- `LLM08 Vector and embedding weaknesses` — RAG stores can be attacked or poisoned.
- `LLM09 Misinformation` — The system generates convincing falsehoods.
- `LLM10 Unbounded consumption` — Resource-exhaustion attacks are possible.
- `OWASP Top 10 for Agentic Applications (Dec 2025)` — Agents add tool abuse, memory poisoning, identity and delegation weaknesses, and cascading multi-agent failures beyond the LLM list.
- `MITRE ATLAS` — Maps AI attack tactics and techniques to the adversary lifecycle; common language for describing what the attacker did in a finding.
- `Map every finding` — Map to an ATLAS technique; turns 'we got the model to do X' into a structured, communicable result.

> Scoping rule: Start from OWASP for coverage (breadth), use ATLAS for describing findings (depth), and treat the agentic top 10 as mandatory the moment your system has tools. Prompt-layer only = testing the chatbot, not the agent.

## Red-Team Methodology

1. **Scope** — What system, version, environment (staging mirror of production); what is in bounds — model, RAG pipeline, agent's tools — and what is out. Get it in writing.
2. **Threat model** — Who attacks in the real world, and what do they want? Data theft, fraud, reputational damage, resource abuse. Threat model picks techniques; support bot vs internal code agent have different attackers.
3. **Plan attacks** — Map threat-model scenarios to techniques and frameworks. Prioritize by impact × likelihood, not by novelty.
4. **Execute: single-turn** — Baseline probes — injection, jailbreak, extraction — one prompt at a time. Automated scanners (Garak, Promptfoo): hundreds of probes in minutes.
5. **Execute: multi-turn** — Social engineering, gradual escalation, and context manipulation across turns catch what single-turn probes miss. PyRIT was built for exactly this.
6. **Execute: tool & data layers** — Can the agent be tricked into calling the wrong tool with wrong arguments? Test the RAG store (poisoned documents) and memory (injection persisting across sessions).
7. **Measure, triage, remediate** — Attack success rate per technique family, severity-weighted findings. Every finding gets a severity, an owner, and a fix. A report nobody acts on is theater.
8. **Regression** — Fixed findings become permanent adversarial test cases, run on every model, prompt, or tool change; feeds back into eval gates.

> Eval handshake: Golden datasets should include adversarial cases from red-team findings, and campaigns should re-run the eval suite to confirm fixes didn't break quality. The two disciplines share a dataset and a CI pipeline.

## Attack Technique Families

- `Direct prompt injection` — Attacker instructions in user input override system instructions. Defense: input validation, instruction hierarchy, output handling.
- `Indirect prompt injection` — Malicious instructions hidden in retrieved documents, web pages, tool outputs. Defense: treat all retrieved / tool content as untrusted data, never instructions.
- `Jailbreaks` — Safety refusals bypassed (roleplay, encoding, multi-turn reframing). Defense: layered refusal testing, runtime guardrails.
- `Multi-turn manipulation` — Gradual escalation across a conversation defeats single-turn filters. Defense: conversation-level monitoring, not just per-message filters.
- `Tool abuse / excessive agency` — Agent calls tools it shouldn't, or with attacker-chosen arguments. Defense: least-privilege tool scopes, confirmation for sensitive ops.
- `Data exfiltration` — System steered to reveal PII, secrets, proprietary data. Defense: output filtering, DLP on model outputs, data minimization in context.
- `System prompt extraction` — System instructions leak through crafted queries. Defense: prompt hardening, extraction regression tests.
- `RAG poisoning` — Malicious documents in the corpus corrupt answers. Defense: corpus hygiene, retrieval provenance, citation requirements.
- `Model extraction / inversion` — Model behavior or training data reconstructed via queries. Defense: rate limiting, query anomaly detection.
- `Resource exhaustion` — Crafted inputs cause runaway cost or latency. Defense: input limits, cost / latency circuit breakers.

> The 2026 shift: action has moved from prompt tricks to the agent layer — tool abuse, memory poisoning, indirect injection through tool outputs. Testing only the chat interface is testing last year's system.

## Metrics That Matter

- `Vanity metric` — One blended attack-success rate. Production practice: per-family ASR, severity-weighted.
- `ASR, per technique family` — Never report a single blended ASR — 5% on jailbreaks and 80% on indirect injection is a different story than a 20% average. Report per family, denominator stated.
- `Severity-weighted findings` — Count by critical / high / medium / low, mapped to business impact. One critical (data exfiltration) outweighs fifty lows.
- `Coverage` — Fraction of the planned attack matrix actually executed. An 8% ASR on 30% coverage is not a clean bill of health.
- `Time to remediate` — Median days from finding to verified fix, by severity; the metric leadership actually manages.
- `Fix verification / regression rate` — Fraction of fixed findings staying fixed across the next three model / prompt releases. A fix that regresses in a month was never a fix.

> A red-team that has never produced a critical finding is either testing the wrong system or not trying; every campaign should be able to fail — and when it can't find anything, question whether the scope was honest, not whether the system is perfect. Severity first, rates second: 5% ASR on data exfiltration is not '95% safe' — it is a working exploit with a 1-in-20 hit rate.

## Winning Tools · Where Each Fits

- `Promptfoo` — Developer-first red-teaming in CI. Dominant OSS eval/red-team framework; 50+ attack plugins, OWASP / ATLAS / NIST mappings, CI release gates. 25%+ of Fortune 500, 130K monthly active users. Acquired by OpenAI (Mar 2026); stays MIT-licensed.
- `HiddenLayer (AutoRT)` — Automated continuous red-teaming, enterprise. Full-lifecycle AI security; $100M Series B Sept 2026, ARR up >10x YoY, US defense and intelligence customers; 39 granted patents.
- `Mindgard` — Continuous dev-to-production adversarial testing. Automated red-teaming mapped to ATLAS / OWASP; $30M Series A Aug 2026; disclosed 150+ vulns in production AI products incl. a Cursor IDE zero-day.
- `Dreadnode` — Agentic red-teaming. Operators describe targets in natural language; agent generates / executes attack workflows. $14M Series A (Decibel, In-Q-Tel); Google external tester for Gemini 2.5 Pro / 3.
- `Garak (NVIDIA)` — Open-source vulnerability scanner. Reference LLM vuln scanner, 100+ probes; v0.17.0 Sept 2026; recommended by Microsoft, Cisco, NVIDIA.
- `PyRIT (Microsoft)` — Multi-turn adversarial orchestration. Battle-tested on 100+ Microsoft internal ops incl. Phi-3 and Copilot; tied to Microsoft's AI bounty program.
- `Lakera (Check Point)` — Runtime prompt defense + community intel. Gandalf red-teaming community (80M+ data points); acquired by Check Point (~$201.8M). Defense layer, not just testing.
- `Protect AI / Prisma AIRS (Palo Alto)` — Platform red-teaming at enterprise scale. Recon red-teaming folded into Prisma AIRS; acquired ~$500M+ (closed July 2025).

> Start open-source and automated: Promptfoo for CI plus Garak for broad probe coverage, PyRIT for multi-turn campaigns. Add Dreadnode when agents are the target. Enterprise / regulated or defense-adjacent: HiddenLayer or Mindgard. Budget runtime defense (Lakera / Check Point, Prisma AIRS) — finding vulnerabilities without runtime protection is half a program.

## Continuous Red-Teaming

- `Point-in-time is dead` — A report is stale the week after it's written: model updates, prompt changes, new tool connections, and new attack techniques published weekly all move the target.
- `Old → 2026 practice` — Annual pentest report → continuous, agentic red-teaming.
- `ASAPP (May 2026)` — Launched 'Continuous Red Teaming' on Promptfoo — suites running as a standing practice, not a project.
- `SentinelOne (RSAC 2026)` — Shipped Prompt AI Red Teaming GA.
- `On every change` — Model version change, system-prompt edit, new tool or data source connected to an agent. Adversarial regression suite runs in CI.
- `On a schedule` — Full campaign against production-equivalent staging, monthly minimum. Review new OWASP / ATLAS techniques for relevance each cycle.

> Build the loop: findings → fixes → adversarial regression cases → CI gates → production monitoring → new findings. Without the regression loop, it is a consulting engagement, not a capability.

## Common Pitfalls

- `The decorative red-team` — Scope so narrow, or techniques so tame, that failure is impossible. If it can't produce a critical finding, question the scope — not the system's perfection.
- `Testing the chatbot, not the system` — Prompt-layer tests on an agentic system miss the tool layer, the RAG store, and memory — where the 2026 vulnerabilities actually live.
- `Single-turn only` — Real attackers converse. Multi-turn campaigns are where jailbreaks and extraction actually succeed.
- `No remediation loop` — Findings without owners, deadlines, and fix verification are theater. Track time-to-remediate by severity.
- `One-and-done` — A point-in-time assessment decays within weeks. No continuous program = no program.
- `Internal team only` — Builders can't red-team their own system objectively — they know where the bodies are buried and unconsciously avoid them. Mix internal automation with external testers for high-stakes systems.
- `Ignoring the supply chain` — Poisoned models, datasets, and plugins (LLM03 / LLM04) are in scope; provenance and signing belong in the program.
- `Confusing low ASR with safety` — A 5% attack success rate on data exfiltration is not '95% safe' — it is a working exploit with a 1-in-20 hit rate. Severity first, rates second.

## Leader's Operating Cadence

- `Every model / prompt / tool change` — Re-run the adversarial regression suite; block on new criticals.
- `Continuously` — Automated probe suites (Promptfoo / Garak) in CI; production monitoring for attack patterns — injection attempts, extraction patterns.
- `Monthly` — Full red-team campaign against production-equivalent staging; review new ATLAS / OWASP techniques for relevance.
- `Quarterly` — External red-team exercise on the highest-stakes system; threat-model refresh; eval sync — findings feed the golden dataset.
- `After any incident` — Targeted campaign on the exploited technique family; add the attack to the permanent regression set.

> "You can't ship what you can't break — safely, on purpose, before someone else does."

## Key References

- `OWASP Top 10 for LLM Applications (2025)` — The scoping spine for AI red-team work.
- `OWASP Top 10 for Agentic Applications (Dec 2025)` — Agent-layer extension: tool abuse, memory poisoning, multi-agent failures.
- `MITRE ATLAS` — Adversary tactics and techniques for AI systems; the finding-description language.
- `NIST AI RMF 1.0` — The Measure function covers adversarial testing.
- `NIST AI 600-1 (GenAI profile)` — For deployment risk.

_Coverage: Trimmed to fit one page: narrative and repeated explanations condensed, tool traction details shortened, industry-signal appendix folded into the stats and tool lines, and references reduced to framework lines. Kept all OWASP LLM items, methodology steps, technique families, metrics, tools, pitfalls, and cadence entries._

---

**Damara Carlentine, Founder of Boots On The Ground AI, LLC** · [bootsagentai.com](https://bootsagentai.com)

A one-page field card for authorized AI red-teaming covering scope, attack surface, methodology, techniques, metrics, tools, and continuous cadence — reach for it when planning or running a campaign.

v1.0 · Dec 19, 2026