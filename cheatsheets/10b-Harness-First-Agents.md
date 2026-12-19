# Harness-First Agents

> FIELD CARD / PRODUCTION AGENTS

**Boots On The Ground AI** — Founder, AI Applied Software Engineer · 25 years experience building enterprise agentic AI systems

Build what will judge, watch, stop, and hand over the agent before you give it tools. Peek, copy one block, prove the exit test, then move on.

**Context > Contracts > Evals > Traces > Permissions > Human Gates > Failure Handling**

## Why Harness First

- `Do not start with the agent` — Start with the system that will judge it, watch it, stop it, and hand it over. Build that harness, prove it on boring test cases, only then give the model tools.
- `Who this is for` — A local business owner who wants one workflow automated safely, and an enterprise team that needs the same workflow to pass security, compliance, and an audit. The harness is the same; the weight of each layer changes.
- `40%+` — GitHub pull requests started with an agent's first draft in September 2026, up from 17% in March. Writing code got cheap.
- `17.6 hrs` — Median wait for review on an agent pull request, vs. 3.4 hours for a human-written one. Review — the harness — is now the bottleneck.
- `40%+ cancelled` — Share of agentic AI projects Gartner expects to be cancelled by the end of 2027, over cost, unclear value, or weak risk controls.
- `86%` — Share of enterprise agent pilots cited in meetup prep that never reach production at all. The pilot is not the hard part.
- `Evals before autonomy` — Traces before trust. Permissions in architecture, not in a prompt. A human gate before anything irreversible.
- `Own the evals` — The most valuable person on an engineering team will be whoever owns the evals — and can prove what shipped is safe.

> The 86% pilot figure is presented without a single primary source — treat it as a conversation point, not a citable statistic.

## The 7 Harness Layers

- `1. Context` — Curated, versioned business context: policies, menus, procedures, product data. Agents fail most often on missing/inconsistent context, not reasoning. Done: every source named, owned, dated; stale context flagged, not silently used.
- `2. Contracts` — Typed inputs/outputs for every tool call (schemas, not free text). The model proposes; code validates. Done: invalid tool calls rejected by code, with a typed error the agent can read.
- `3. Evals` — Golden dataset of real cases with expected outcomes, run on every change, failure cases on purpose. Done: a score exists, a threshold exists, a failing run blocks release.
- `4. Traces` — Every run recorded: prompt, context retrieved, tools called, cost, latency, final answer. Done: replay any bad answer and point to the exact step that went wrong.
- `5. Permissions` — Scoped identity per agent and per tool. Least privilege, enforced in code and infrastructure — never in a prompt. Done: agent physically cannot call a tool or read data outside its scope.
- `6. Human gates` — Named human approval before irreversible, costly, or customer-facing actions. Done: no irreversible action completes without a recorded human yes.
- `7. Failure handling` — Timeouts, bounded retries, fallbacks, a kill switch, and a safe message to the user when it stops. Done: you have tested the kill switch; it works in seconds, not in theory.

> You cannot enforce permissions in a prompt. "Please do not share other customers' data" is documentation. A scoped token that cannot read other customers' data is architecture. Build the second one.

## Orchestration Frameworks

- `Split the decision into three` — Orchestration, evaluation, and observability. Most common mistake: choosing one framework and expecting it to do everything.
- `LangGraph — Python, TypeScript` — Stateful production agents, explicit control flow, human-in-the-loop, durable execution. Watch out: steeper learning curve; pair with LangSmith for traces.
- `Pydantic AI — Python` — Type-safe agents where contracts matter — a natural fit for harness-first work. Watch out: smaller ecosystem than LangGraph.
- `CrewAI — Python` — Fast role-based multi-agent prototypes, research and content crews. Watch out: easy to demo, easy to under-govern; add your own gates.
- `Microsoft Agent Framework — .NET, Python` — Enterprise Azure / .NET shops (successor to AutoGen + Semantic Kernel). Watch out: best inside the Microsoft ecosystem.
- `OpenAI Agents SDK — Python, TypeScript` — Lightweight agents, handoffs, built-in tracing, OpenAI-centred builds. Watch out: lighter control for complex state.
- `No framework (plain code) — Python` — One narrow workflow, few tools — often the right local-business answer. Watch out: you own the loop, retries, and state yourself.

## Evals, Traces & Guardrails

- `Traces + evals: LangSmith, Langfuse (open source)` — Langfuse is the self-hostable default; LangSmith is tightest with LangGraph.
- `Prompt / regression testing: promptfoo, pytest + golden datasets` — Run in CI like unit tests — a failing eval blocks the merge.
- `RAG quality: Ragas` — Faithfulness, answer relevance, context precision/recall.
- `Tool standard: Model Context Protocol (MCP)` — Now the default way to give agents tools; scope each MCP server least-privilege.
- `Typed contracts: Pydantic (Python), Zod (TypeScript)` — One schema shared by agent, tools, and evals.

> Scope each MCP server least-privilege.

## Languages & Code Shape

- `Python (default)` — Agent, eval, and data ecosystem is Python-first; fastest path for a local business.
- `TypeScript (when the product lives there)` — Choose when the product is already a TypeScript / Next.js app and the owning team lives there — handoff beats preference.
- `.NET (Microsoft enterprise only)` — Use only in a Microsoft enterprise shop, via the Microsoft Agent Framework.
- `Read it top to bottom` — Context is scoped, output is typed, the run is traced, the eval is a gate, and the human decision sits outside the loop.

```
from pydantic import BaseModel
class Answer(BaseModel):
    text: str
    sources: list[str]
    confidence: float
# 1. Golden cases live in version control, like tests
GOLDEN = load_cases("evals/golden.jsonl") # real cases + known failures
# 2. Every run is traced and scored before a human ever sees it
def run_with_harness(question: str) -> Answer:
    with trace("agent-run") as t:
        ctx = retrieve(question, scope="current_customer_only")
        raw = agent.run(question, context=ctx, tools=SCOPED_TOOLS)
        ans = Answer.model_validate(raw) # contract: reject, don't guess
        t.log(cost=raw.cost, tools=raw.tool_calls)
        assert eval_score(ans, GOLDEN) >= 0.85 # gate: fail = no release
        return ans
# 3. Irreversible actions never run inside the agent loop
# The agent proposes. A named human approves. Code executes.
```

> Irreversible actions never run inside the agent loop. The agent proposes. A named human approves. Code executes.

## Folder Layout That Hands Over

- `app/` — The agent — intentionally the smallest folder.
- `harness/` — Context, contracts, evals, traces, permissions, gates. In a harness-first build, the harness is the product and the agent is a component inside it.
- `HANDOFF.md` — How the owning team runs, scores, and stops it.

```
project/
  app/ # the agent - intentionally the smallest folder
  harness/
    context/ # versioned business context + owners + dates
    contracts/ # Pydantic / Zod schemas for every tool
    evals/ # golden.jsonl, failure cases, scoring code
    traces/ # trace config, cost + latency budgets
    permissions/ # scoped tool lists, identity, secrets handling
    gates/ # human-approval flow + kill switch
  tests/ # ordinary unit + integration tests
  HANDOFF.md # how the owning team runs, scores, and stops it
```

> If app/ is the biggest folder, the order went wrong.

## Universal Runbook — Steps 0 to 8

1. **0 · Pick one workflow and one owner** — One job, one measurable outcome, one named human accountable when the agent is wrong. Exit: "This agent does X, for Y, and Z owns it."
2. **1 · Write the failure list first** — The 10 ways this workflow can go wrong, ranked by harm. Include confident-but-wrong, wrong-customer data, runaway cost. Exit: list exists and owner signed it.
3. **2 · Build the context layer** — Collect, clean, version, date the business context. Remove contradictions — the agent will find them before you do. Exit: every source has an owner and a date.
4. **3 · Define contracts for every tool** — Typed schemas in, typed schemas out. No tool accepts free text where a value should be validated. Exit: a deliberately bad tool call is rejected by code.
5. **4 · Build the eval set before the agent** — At least 30 golden cases from real work, including at least 5 known failures. Set the pass threshold now, while you are honest. Exit: eval runs end-to-end against a stub that returns canned answers.
6. **5 · Wire traces, cost, and latency budgets** — Every run logged with cost and tools called. Per-run and per-day spend ceiling that stops the system, not just warns. Exit: replay yesterday's worst run step by step.
7. **6 · Scope permissions and build the kill switch** — Least-privilege identity per tool. Test the kill switch out loud, with the owner watching. Exit: system stops in seconds in a live test.
8. **7 · Now build the agent — the smallest one that passes** — One model, fewest tools, no autonomy you have not evaluated. Run the eval; fix harness or context first when it fails, prompt-tweaking is last. Exit: score at/above threshold on two consecutive runs.
9. **8 · Shadow, gate, then release in rings** — Shadow mode against real work without acting, then human-gated, then limited autonomy for lowest-risk cases only. Exit: two clean weeks at each stage, real failures promoted into the eval set.

> Do not skip ahead. Each step has an exit test — if it fails, you are still on that step, no matter how good the demo looks. Every production failure becomes a permanent eval case the same week.

## Track A Local — Stack & Timeline

- `For` — A restaurant, med spa, shop, or small service business. Owner is the human gate, budget is real; "enterprise-grade" means it works on a Tuesday night, not that it has a compliance department.
- `Language` — Python, single repo.
- `Agent` — Plain code or LangGraph — no multi-agent crew.
- `Context` — Their real documents — menus, policies, price lists — in one versioned folder.
- `Evals` — promptfoo or pytest + a 30-case golden file the owner helped write.
- `Traces` — Langfuse (free / self-hosted) or LangSmith free tier.
- `Hosting` — What they already pay for, or one small cloud service.
- `Gate` — Owner approves in a simple queue / text before anything customer-facing sends.
- `Days 1-2` — Steps 0-2 — one workflow, failure list, clean context.
- `Days 3-5` — Steps 3-5 — contracts, 30 eval cases, traces + spend ceiling.
- `Days 6-8` — Steps 6-7 — scoped tools, kill switch, smallest agent.
- `Days 9-14` — Step 8 — shadow mode with staff, then gated live use. About 2 weeks total.

## Local Example & What to Skip

- `Workflow` — Draft the shift handoff summary from the day's notes, menus, and policies.
- `Context` — Current menu, allergen list, shift policies — dated and owned by the manager.
- `Eval cases` — 30 real handoffs, including a sold-out item and an allergen change.
- `Gate` — Manager approves every summary before the next shift sees it.
- `Kill switch` — One toggle — the system falls back to the paper handoff, no drama.
- `Skip (on purpose)` — No multi-agent orchestration, no custom platform, no fine-tuning.
- `No autonomy in v1` — No autonomy on refunds, bookings, or customer messages in v1.
- `No unneeded tool` — No tool the workflow does not need this month.

> Local-business failure mode: skipping the eval set because "we'll just eyeball it." Eyeballing is how a confident, wrong allergen answer reaches a customer. 30 cases is one afternoon. Do the afternoon.

## Track B Enterprise — Stack

- `Identity` — SSO / SAML, per-agent service identity, secrets in a vault — never in code or prompts.
- `Frameworks` — LangGraph or Microsoft Agent Framework; MCP servers scoped per team.
- `Evals in CI` — Eval suite runs on every pull request; a regression blocks the merge, like a failing test.
- `Observability` — LangSmith or Langfuse enterprise, traces retained to policy, cost by team and use case.
- `Data` — Tenant-scoped retrieval, residency and retention enforced in the retrieval layer.
- `Audit` — Append-only, tamper-evident log of every action, approval, and stop.
- `Governance` — NIST AI RMF / ISO 42001 mapping, model and prompt versions pinned and reviewable.

> Every lean-track step still happens — enterprise adds identity, audit, and rollout discipline on top; it does not replace the harness with paperwork.

## Enterprise Rollout & Gate

- `Weeks 1-2` — Steps 0-3 + security review of context and tool scopes.
- `Weeks 3-4` — Steps 4-6 — eval suite in CI, trace retention, kill-switch drill.
- `Weeks 5-6` — Step 7 + shadow mode in one business unit.
- `Weeks 7-10` — Step 8 — gated release, then ringed rollout (one team, one region, then scale). Typically 6 to 10 weeks.
- `Named accountable owner` — A named accountable owner per agent — not a team, a person.
- `Evidence packet` — Ready before anyone asks: eval results, trace samples, approval records, kill-switch test.
- `Review bottleneck planned for` — Agent output waits a median 17.6 hours for review, so staff the review, do not just ship the agent.
- `Incident path` — Who is paged, what the kill switch stops, what customers are told.
- `Local vs. Enterprise: gate / eval / identity` — Owner vs. named approver + audit record; script run manually + on change vs. CI gate blocks merge; one scoped API key per tool vs. SSO, vault, per-agent identity.
- `Local vs. Enterprise: traces / rollout / timeline` — Free tier, 30 days vs. retained to policy, cost by team; shadow then gated live vs. shadow, gated, ringed scale; about 2 weeks vs. 6-10 weeks.

## Release Gate — All Must Pass

- `[ ] Eval score` — At or above threshold, on two consecutive runs, with failure cases included.
- `[ ] Typed contracts` — Every tool call validated against a typed contract; a bad call is rejected in testing.
- `[ ] Trace replayed` — Full trace replayed for the worst recent run; the failing step is identified.
- `[ ] Permissions tested` — Tested from outside the agent's scope — and refused.
- `[ ] Kill switch tested live` — With the owner present, in seconds.
- `[ ] Human approval recorded` — No irreversible action completes without a recorded human approval.
- `[ ] Spend ceiling stops` — Spend ceiling triggers a stop, not just an alert.
- `[ ] HANDOFF.md written` — How to run it, score it, stop it, and own it.
- `Score rule` — At least 80/100, no dimension below 70%, and any irreversible action without a human gate is an automatic fail, no matter the score.

> Any irreversible action without a human gate is an automatic fail, no matter the score.

## Talk Track — Find Real Work

- `"What did you have to rebuild to get your agent into production?"` — Anyone with a real answer is a builder. Anyone without one is a prospect.
- `"Who owns it when the agent is wrong?"` — If there is no name, that gap is the job.
- `"What's your eval story?"` — One question separates demo people from production people.
- `If you remember nothing else` — 2026: writing code got cheap, deciding what ships got expensive. 2027: the eval becomes the product.
- `Build the harness before the agent` — And be the person in the room who can say exactly how.

_Coverage: Trimmed to fit one page: full LinkedIn post text (key lines kept), adjacent-playbook comparison, positioning line, and source list left off; Local vs. Enterprise table condensed to two rows; framework watch-outs, layer 'done when' tests, and step exit tests tightened but kept. Explanatory prose condensed to term/desc pairs; code and folder blocks kept._

---

**Damara Carlentine, Founder of Boots On The Ground AI, LLC** · [bootsagentai.com](https://bootsagentai.com)

A harness-first reference for building production agents with context, contracts, evals, traces, permissions, human gates, and failure handling, for local and enterprise rollouts.

v1.0 · Dec 19, 2026