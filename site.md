# David Hynes

**AI Delivery Lead. What we build has to survive how fast cybersecurity is changing.**

AI agents now find and exploit software flaws in minutes. I take AI from pilot to daily use built to hold up against that: rules enforced outside the model, the critical ones proved, a person accountable for every outcome, and a return you can measure. I run AI delivery end to end for startups and growing companies: scope it and set the roadmap with leadership, ship it with engineers, govern it, and get the team using it. Systems in production at Wärtsilä USA and a Tier-1 advisory firm, and account-intelligence agents for Ndustrial's sales team, backed by eight years of leading change in hospitality.

Remote in your time zone, or on-site anywhere. Melbourne is home base and I will relocate for the right role. Available within four weeks.

Proof points: 65% less admin for Wärtsilä's Head of Business Development; 60% less review time on acquisition analysis at a Tier-1 firm; 112 untapped accounts found for Ndustrial in public EPA filings; 16+ venues led through change.

This file is the agent-readable version of the website at `index.html`. The interactive demos (gate visualiser, suppression auditor) run in the HTML; their logic and constants are described below.

## Contact

- Email: d.hynes.mnk@gmail.com
- Phone: +61 411 039 718
- LinkedIn: https://www.linkedin.com/in/david-hynes-b22608249
- Code: https://github.com/dhynesmnk-cyber
- CV: https://davehynes.netlify.app/cv.pdf (PDF) and https://davehynes.netlify.app/cv.md (Markdown)
- Location: Melbourne home base. Remote, hybrid or on-site, and open to relocating anywhere for the right role.
- Availability: within four weeks.
- Right to work: Australian citizen. Contract through my Australian ABN or US LLC.

## What I am looking for

An AI Delivery Lead role, full-time or on contract. I want to own AI delivery from the first leadership conversation to a team that uses it every day: scope the work, ship it with engineers, govern it, and measure adoption and return. Startups and growing companies, where one person can own that whole path, suit me best.

- Full-time: AI Delivery Lead or Head of AI Delivery. I own delivery end to end and build the habits that keep it working after launch.
- Contract, six months or more: take an AI initiative from pilot to production, then hand it over with the evals, governance and training in place.

Remote, hybrid or on-site: your call.
- Remote: I work your team's core hours in any time zone, so the distance shows up on a map and nowhere else.
- Hybrid: remote day to day, and in the room for kick-offs, workshops and the meetings that need a face. I travel for them.
- On-site: open to relocating anywhere for the right role. Melbourne is home base today.

Related titles: AI Program Manager, Applied AI Delivery Lead, Head of AI Delivery.

## Why it matters now

Attackers now hand the work to AI agents. Testing alone can't keep pace. In 2026 AI started finding software flaws faster than teams can patch them, and attackers started pointing agents at live systems. A test checks the cases someone thought to write. A proof checks every case a rule covers, and this quarter the tools to write proofs at delivery speed arrived.

- 11 minutes: for attackers' AI agents to go from mapping an application to writing files on its server, through a flaw nobody knew about (Amazon Threat Intelligence, 20 November 2026). https://aws.amazon.com/blogs/security/chinese-nexus-actors-cairn-ai-agents-found-a-zero-day-on-their-own/
- 10,000+: high- or critical-severity vulnerabilities found in a month by one AI model (Claude Mythos Preview) and about 50 partners (Anthropic, Project Glasswing update, 22 May 2026). https://www.anthropic.com/research/glasswing-initial-update
- 2 weeks: average time to patch each of those high- or critical-severity bugs. Finding is now faster than fixing (same source).
- 3.6 months: for the length of task AI agents can complete to double, for attackers and defenders alike (METR, November 2026).

> Most software is riddled with bugs, which AI can now easily find and exploit. The standard defenses against cyberattacks are no longer sufficient: we need ways to prove that code is free of bugs. (Anthropic Frontier Red Team, October 2026)

What I'm building into delivery for the next three months (December 2026 to March 2027). At that doubling rate, the agents of March 2027 will take on roughly twice the work of today's, on both sides.

- Proved agent rules (AWS Greenlight, preview since 1 December 2026): the rules an agent must follow are written in plain English, turned into formal policy and proved to hold, with conflicts and unapproved access flagged before launch, then enforced outside the agent on every action from deny by default. Runs as a power for Kiro and a plugin for Claude Code and Codex. https://www.aboutamazon.com/news/aws/aws-greenlight-automated-reasoning-ai-agents
- Proofs over code (Anthropic and Theorem, October 2026): models now write formal proofs at scale and a proof checker confirms every line. Claude proved that 239 entry points across 123 open-source libraries never crash on any input under 64 MB, and found bugs that had survived years of testing on the way. In delivery, it belongs on the small, critical functions where one bug would be a breach. https://www.anthropic.com/research/formal-verification
- AI security review on every change: attackers already use AI agents to find flaws, so scan your own code with AI on every change and shorten the time from finding a bug to shipping the fix. After Project Glasswing, Anthropic's advice to software developers was to shorten their patch cycles.
- Sandboxes that check every action: every tool call and network request is checked before it runs, and anything not approved is refused, so a model talked into something by a web page or an email still can't take an action the rules don't allow. Greenlight deploys its proved rules to AgentCore Gateway or AWS's open-source Strands Box sandbox. https://aws.amazon.com/greenlight/

More on the formal verification page (#/gov-verify), below.

## How I run delivery

Anyone can build an AI tool today. I get teams to rely on it. The plan I run, from the first conversation with leadership to a team that uses the system every day (timings are typical for one initiative; real projects vary):

1. Decide (weeks 1 to 2): agree the use case, what success looks like, the return it should earn and the risks. Leadership signs off the scope and a one-page roadmap.
2. Pilot with an eval gate (weeks 2 to 4): build a working slice and test it against a fixed set of real cases. Go or no-go rests on evidence.
3. Ship and govern (weeks 4 to 8): roll out with a named owner, a review queue for exceptions, tracing, and guardrails enforced outside the model, with the rules that must never break proved first. The company can see the work and stand behind it.
4. Adopt and measure (ongoing): I write the training and coach the team. Adoption and return are measured and reported monthly, so you know it is paying off.

Who I work with:
- With leadership: what is worth building, what good looks like, and board-defensible payback, privacy and vendor terms. Turned executive AI goals into a governed plan delivery teams could run (Tier-1 firm). [Good Potatoes](https://goodpotatoes.netlify.app/): judge AI like any other spend.
- With engineers: close enough to the code to read it, test it and sign off on evidence. 49 ingestion gates, eval drift-quarantine, 128 automated tests.
- With teams: I write the training myself and coach people to lead the change. [AI Without the Sales Pitch](https://aicoursework.netlify.app/), eight years coaching venue staff, 50 winemakers coached into online B2B trading.

## Selected work

### Ndustrial: Coldpath + Eventpath, finding the customers you are missing, then meeting them
Account-intelligence agents for Ndustrial (https://www.ndustrial.com/), energy-optimisation software for the cold chain. Sept to Oct 2026, contract. Data real, code published with the client's permission. Code: https://github.com/dhynesmnk-cyber/coldpath

Delivery summary: Brief: find the cold-chain operators missing from the CRM, then get the sales team in front of them at the events they attend. Stakeholders: Ndustrial's Head of Product Marketing, and the six-person sales team they lead. Timeline: Sept to Oct 2026. My role: designed and built both agents as a contractor, and owned the reliability layer (what may be trusted, what a person must review, and what must never reach outbound). Outcome: 112 untapped accounts absent from the CRM, each with sourced evidence, and event intelligence on the 44 key accounts. How it was checked: 128 automated tests, 43/43 integration checks, two pre-launch defects kept as regression tests, and a person approves every event signal.

Ndustrial's Head of Product Marketing leads a six-person sales team that kept buying contact lists. The lists showed who exists and never who they were missing. I built two agents for that team. Coldpath reads public EPA filings on chemical use and storage to find the cold-chain companies absent from their CRM. It runs ingestion, resolution and suppression autonomously, delegates research to sub-agents, and hands a person an evidenced shortlist to sign off. Eventpath then finds where those accounts will be at industry events and, once the team is registered, ranks the attendee list and drafts introductions. A person signs off every lead, and a salesperson sends every message.

Numbers: 1,382 facilities read from the EPA register; 49 specified safety gates; 272 aliases resolved to 126 real accounts; 112 untapped accounts absent from the CRM; 128 automated tests.

The story: Ndustrial makes energy-optimisation software for the cold chain (refrigerated warehouses, cold-storage logistics and food production). Purchased lists quietly include existing customers under subsidiary names and arrive with no evidence. We reframed the question to: which companies in our market are absent from our CRM, and why would they take the call? The answer was regulatory. Any US facility holding more than 10,000 lb of anhydrous ammonia must file a Risk Management Plan with the EPA, and those filings are public (name, address, industry, chemical quantity, accident history, grid region). That makes the register a near-complete, regularly updated census of the cold-chain market, free of charge.

What I owned: fetching the data was the easy part. The real work was deciding what may be trusted, what a person must review, and what must never reach outbound, then proving those decisions in code. The agent ranks and pursues leads on its own. A person owns the final sign-off, and that policy lives in the export filter.

Pipeline: public register (1,382 EPA filings) -> safety gates (pass / warn / refuse) -> entity resolution (same company, many names) -> customer check (do not pitch your own client) -> whitespace (register minus CRM = 112) -> research (sub-agents cite or drop) -> human sign-off (agent runs, person owns outcome) -> CRM (confirmed leads + briefs).

Part two, Eventpath: meet them where they will be. Eventpath takes the 44 key accounts from Coldpath's EPA research and watches four industry events for them: GroceryShop, the IDDBA Show, ASHRAE conferences and FMI events.
1. Before the event, public signals. The agent collects public evidence that a key account is exhibiting, speaking, sponsoring or attending: official speaker pages, exhibitor directories, sponsor pages and company newsrooms. Every signal carries its source link, the exact words on the page, and a confidence score from six weighted factors (type of participation, source quality and name match at 0.24 each; independent corroboration at 0.12; recency and event certainty at 0.08 each) with hard caps: an event without confirmed dates can never score above 0.60, and nothing ever scores 1.00. No signal counts until a person approves it; a rejection needs a reason; every decision is logged. Briefing notes are built from approved signals only.
2. Once the team is registered, the attendee list. When the sales team is confirmed as attendees and the event's own web app gives them access, the agent reads the attendee list in its JSON form through that same access, ranks the people worth meeting against the key accounts, prepares the context for each, and drafts introductions and meeting requests. A salesperson approves and sends each one.
Rules: the agent sends nothing itself; no CRM writes; no bought lists; gated sources only with the team's own access; $0 tool spend against a $60 monthly cap. Sources are classed approved, degraded or blocked; a blocked source is recorded and never worked around.
First live run, 17 September 2026: 22 seconds, 10 public signals across 7 of the 44 accounts (seven speakers and three sponsors at GroceryShop 2026), all held for a person to check.
Screenshots (names replaced with placeholders to keep the client's target list private): https://davehynes.netlify.app/img/eventpath-dashboard.webp (account dashboard), https://davehynes.netlify.app/img/eventpath-evidence.webp (one signal's evidence), https://davehynes.netlify.app/img/eventpath-score.webp (its six-factor confidence score).

Two bugs caught before launch, now permanent regression tests:
1. A number that was not real. A self-reported units error makes a marine terminal (Neches Terminal, 89 million lb) the highest-scoring cold-chain prospect in the country. Root cause: EPA data is self-reported and may contain errors; trusting a field just because it exists was the defect. Fix: a distribution check, anything above ten times the 99th percentile is excluded from scoring and sent for human review with its reason recorded. Nothing is silently dropped.
2. A prospect that vanished. VersaCold matched Americold at 0.79 whole-string similarity and was suppressed as a customer, because the metric rewarded shared generic words like "logistics". Fix: a match needs at least one shared distinctive word; generic and weak words are stripped first; typo tolerance applies only to distinctive words at >= 0.84. VersaCold is now a named regression test. Fuzzy similarity alone never suppresses a record; it goes to a person.

Live demos (in the HTML):
- Gate visualiser: pick a record and watch the safety checks respond. Constants from the 13 September 2026 pull: median 20,000 lb, p99 158,000 lb, outlier threshold 1,580,000 lb (10x p99). A refusal is a success state.
- Suppression auditor: type any two company names; the real matcher (ported from `app/src/lib/resolve`, `match.ts` + `normalise.ts`) decides whether they are the same company. Verified results: VersaCold Logistics vs Americold Logistics = not a match (score 0.316), sent to a person; Lineage LLC vs Lineage, Inc. = match (0.990); Americold Logistics, LLC vs Americold Realty Trust = match (0.990); Kroger vs The Kroger Co. = match (0.990); Sysco vs Kroger = not a match (0.000); Perdue Farms Incorporated vs Perdue Farms, Inc. = match (0.990).

How it is built: every gate is a pure function with a test (takes a record and context, returns pass / warn / refuse with a reason; no database, network or model inside, so the acceptance suite runs on every change). Entity resolution strips legal suffixes and generic industry words, then requires a shared distinctive token (typo tolerance >= 0.84 only on distinctive words). A fuzzy hit alone is never enough; two candidates within 0.12 of each other go to a human. Customer suppression requires positive evidence (exact alias or distinctive-token match). Confidence is earned: regulator publications and filings rank high; a rep's interpretation ranks low and never reaches outbound. The model-judgement sidecar carries provenance hashes, an append-only audit log, versioned scoring rules, and an eval-set drift gate that quarantines all score lifts if a rule or prompt change shifts more than 5 of 50 cases. 128 automated tests; 43/43 integration checks on PGlite and PostgreSQL 16; reproducible reference outputs; idempotent migrations.

Principle: refusing is a success state. A gate that blocks bad data has worked. A gate that lets it through quietly has failed.

### Wärtsilä (USA): AI for data-centre power
Market intelligence and executive operations. Current engagement since September 2026.

Delivery summary: Brief: turn scattered public energy proposals into a qualified pipeline, and give the Head of BD time back for decisions. Stakeholders: Head of Business Development and the commercial team. Timeline: since September 2026 (current). My role: delivery and advisory partner; built the systems, and own reliability, governance and adoption. Outcome: three systems in production; 65% less admin for the Head of BD. How it was measured: mapped the time the Head of BD spent preparing briefs and getting documents in order before conferences, exhibitions and new-target delivery, before and after.

Wärtsilä supplies utility-scale power plants and microgrids for the fast-growing energy needs of US data centres. I work directly with their Head of Business Development, building AI systems that speed up market intelligence and executive operations. I own their reliability and adoption.

What the client says: "David took our AI work from an idea to something I use every day. He scoped it around how I actually work, built the market-intelligence pipeline and my daily brief, and measured the result: about 65% less time on briefing and document preparation. He is as comfortable in a commercial conversation as he is in the technical detail." (Sean Hughes, Head of Business Development, Wärtsilä (USA))

Numbers: 65% less daily admin for the Head of BD; multi-agent pipeline in production; 3 systems (intelligence, triage, briefing).

The story: data centres need enormous amounts of power. The proposals, grid-interconnection requirements and energy filings that signal a real opportunity are public but scattered, unstructured and constant. The commercial team needs to know which ones matter quickly. The Head of BD needs to spend time on decisions instead of drowning in email, messages and call transcripts.

Working with leadership: an advisory and delivery partnership with a senior commercial leader. I translate between the technical systems and the executive decisions they feed, turning raw infrastructure data into a qualified pipeline the commercial strategy can act on, and giving the leader one prioritised brief instead of a flooded inbox.

Systems:
1. Market-intelligence pipeline: a multi-agent research pipeline that monitors, qualifies (evaluation gate) and tracks public energy proposals and grid-interconnection requirements for US data-centre developments, producing a qualified pipeline of power opportunities feeding commercial strategy for large-scale engine power plants. Steps: public proposals -> interconnection -> monitor -> qualify (evaluation gate) -> track -> opportunities to strategy.
2. Executive triage (65% reduction): brings together email, messaging platforms, video-call transcripts and internal notes, then ranks what needs attention first into one prioritised brief. Daily administrative overhead for the Head of Business Development down 65%.
3. Briefing assistant: turns technical and commercial data into conference materials for executive stakeholders.

Reliability and adoption: the pipeline is multi-agent (separate agents monitor sources, qualify candidates against an evaluation gate, and track state over time). The qualify step is a gate with defined criteria; a candidate must meet them before it becomes an opportunity, and anything uncertain is surfaced for a person. The triage toolset normalises heterogeneous inputs into a single ranked brief with provenance. I own the evaluation, the observability and the human adoption, measuring whether the systems change how the team works.

Related: independent research on Australian data centres (power, grid connections, timing).

### Tier-1 advisory: governed AI, sourced claims
AI tooling strategy + acquisition-analysis agent. Enterprise advisory, September 2026, client not named.

Delivery summary: Brief: turn leadership's AI goals into a governed plan delivery teams could run, then put it into practice. Stakeholders: executive leadership, the delivery teams, and the project lead who signs off. Timeline: September 2026. My role: strategy and delivery (governance model, tool selection, and the design of the acquisition-analysis agent). Outcome: 60% less time reviewing acquisition analysis; every tool has an owner and a test.

A professional-services firm had clear AI goals from leadership, but no plan the delivery teams could run, and no governance that let staff use AI with confidence. I turned those goals into a governed tooling strategy, then designed an acquisition-analysis agent where every claim is sourced and a person signs off before anything reaches a client.

Numbers: 60% less time reviewing acquisition analysis; every tool has an owner and a test; human sign-off at the gate.

The story: leadership had set the direction. The missing piece was the middle: which tools to use, the checks each one must pass before it is trusted, and the guardrails around them, with a named owner and a test for every tool. That is what lets staff use AI confidently from day one.

Working with leadership: I translated executive intent into an executable strategy and a governance model the delivery teams could carry out, then designed the engine that puts it into practice. The project lead signs off quickly because the evidence is already in order, with the gate result on the front page.

The engine: target data comes in from approved sources (every item keeps its source); facts go into a fixed format; before anything moves on, an evaluation gate checks source coverage, consistency and compliance; anything that fails goes to a person, is corrected, and is checked again. Steps: gather (approved sources, provenance kept) -> structure (fixed format) -> evaluation gate (coverage, consistency, compliance) -> breakdown (target, numbers, risks, questions) -> lead review (evidence in order, sign-off). Fail the gate? Human review, corrected, re-checked. Nothing reaches a client on machine judgement alone.

Guardrails: role-based access, audit trail, evidence standards, compliance rules, human sign-off.

Governance enforced in code: the strategy specifies, for each tool, an owner, an evaluation gate (source coverage, consistency, compliance), and guardrails (RBAC, audit trail, evidence standards, human sign-off). The agent enforces the gate programmatically: a breakdown only advances when coverage and consistency checks pass, and every claim cites a source that exists. Failures route to a human review queue, are corrected, and re-checked (the same fail-closed, visible-refusal discipline as Coldpath). The result is a breakdown in the same shape every time, with the evidence attached and the gate result on the front page. Review time down 60%.

## The playbook: rules I don't bend

- Every rule has a test, the critical ones a proof: each safety check is a small, predictable function with a reason attached, so it can be tested automatically on every change. The rules that must never break are also proved to hold in every case. No black boxes.
- Refusals stay visible: when the system says no, it keeps the record and the reason where a person can see it. Nothing is silently dropped. The loudest problems are the most visible.
- Autonomous inside, accountable at the edge: agents work independently and delegate to sub-agents. A person owns the final outcome and can pause, redirect or re-scope the run at any time. Autonomy inside, accountability at the edge, enforced in the code.

## Governance & observability

Agents should be as autonomous as possible: a clear mandate, sub-agents to delegate the work, and a human only at the end. That autonomy is only safe when the company can see the work, review it, steer it mid-run, prove the critical rules hold, and stand behind the outcome. So I build the internal tools that make that possible.

- Eval harness: every gate, prompt and scoring rule replayed against a fixed eval set on each change; a drift gate quarantines any score lift that shifts too many cases.
- Trace console: each sub-agent's inputs, outputs, provenance and cost, visible as the work happens.
- Steering controls: pause, redirect, re-scope or add direction mid-run; changes take effect on the next step.
- Review queue & sign-off: exceptions and final outcomes land with a named owner who reviews the evidence and signs off the result.
- Accountability ledger: an append-only audit of decisions, rule versions and who approved what.
- Policy as code: role-based access, evidence standards and compliance rules enforced in the export filter and the gates.
- Formal verification: the rules that must never break, proved to hold in every case and enforced outside the model.

### Eval harness (page: #/gov-eval)

The internal tool that proves an autonomous agent still does what you meant. An eval harness runs your agent against a fixed set of tasks, grades what it actually did, and decides whether a change is allowed to ship. Without it, every prompt edit, model upgrade or new tool is a gamble taken in production.

Why it matters: an autonomous agent delegates to sub-agents and acts across many turns, so a small change can ripple into behaviour nobody intended. The harness turns "it feels worse" into a number you can act on, encodes what success means in code, and lets you trial a new model against your own distribution in hours. Every production failure becomes a new task in the suite, so quality ratchets up instead of drifting.

The dangers of not having it:

- The reactive loop: issues surface only after real users hit them; every fix risks a new regression.
- Regression vs noise: model output varies run to run; without repeated trials over a fixed suite you cannot tell a real decline from randomness.
- Silent drift on change: a model upgrade or prompt tweak shifts the cases you did not write, usually through a tool call nobody checked.
- Grading words, not outcomes: the agent says "your flight is booked" while nothing was booked. A harness that grades the transcript certifies failure.

Reliability numbers (Sierra τ-bench): under 50% task success for the best agents at launch in 2024, and under 25% pass^8 in retail (the same task solved on all eight repeated runs). Today's best models pass 80%+ in a single run on the retail domain, and are still inconsistent across repeats.

How I create it (reference architecture, fail-closed and evidence-first):

1. Define success: tasks and graders, outcome over transcript.
2. Golden dataset: versioned, real distributions plus edge cases.
3. Repeated trials: multiple runs per task to beat noise.
4. Deterministic first: exact checks before any model judge.
5. Calibrated judges: product rubrics plus human calibration.
6. CI regression gate: every change replayed; a fail blocks the ship.
7. Drift quarantine: score shifts held for review.
8. Online evals and review: production scored; humans calibrate.

The discipline: version everything (prompts, rules, datasets) with provenance; keep an append-only record of each run; route failures to a named reviewer; and treat a refusal as a success state. The company owns the harness as internal tooling; vendor platforms plug into it as parts.

> Start with two questions: what would count as doing the job, and what would make a seemingly successful run unacceptable? For agents, that means checking both the result and how the agent got there. (Andrey Khomutov, Senior Data Scientist, Perplexity)

Who is building it for real: the companies shipping it to paying customers.

- Sierra: wrote τ-bench and its successors, the tool-agent-user benchmarks that measure policy-following and consistency across repeated trials (pass^k). https://sierra.ai/blog/tau-bench-shaping-development-evaluation-agents
- Databricks Agent Bricks ($7B revenue run-rate): build, evaluate and govern production agents on governed Unity Catalog data; LLM-as-judge evals; every session traced in MLflow. AstraZeneca, 7-Eleven, Fox Corporation and Block have shipped agents on it. https://www.databricks.com/product/artificial-intelligence/agent-bricks
- Perplexity: publishes a six-step agent-evaluation method (success criteria, real-task test sets, repeatable environments, graders, regression checks, production monitoring), built for high-risk actions like issuing refunds. https://www.perplexity.ai/hub/blog/ai-agent-evaluation
- Braintrust: connects production traces, datasets, experiments, scorers and CI/CD into one eval-driven loop. https://www.braintrust.dev/
- LangSmith: evaluation readiness checklist; separate capability evals from regression evals, with one domain expert owning datasets and judge calibration. https://www.langchain.com/blog/agent-evaluation-readiness-checklist
- Arize / Langfuse: Arize AX pairs evaluation with production observability and online evals; Arize's open-source Phoenix, and Langfuse (acquired by ClickHouse in January 2026), offer tracing and evals self-hosted. https://arize.com/resources/llm-and-agent-evaluation-platforms/

### Trace console (page: #/gov-trace)

The internal tool that shows what every agent is doing, while it is doing it. A trace console records every step an autonomous agent takes: each sub-agent it calls, each tool it uses, what went in, what came out, where the evidence came from and what it cost. It shows all of that to the company while the run is still going.

Why it matters: an autonomous run is a tree of decisions. When the answer comes back wrong, slow or expensive, the final output says nothing about which branch caused it; a trace keeps the whole tree. It is also the only honest way to manage cost: agents use about 4x the tokens of a chat, and multi-agent systems about 15x (Anthropic), so every step needs a meter. The trace is the raw record every other governance tool reads: failed runs become eval tasks, steering acts on the live trace, reviewers sign off against it, and the ledger keeps what must never change.

Numbers: 15x more tokens for multi-agent systems than chat (Anthropic, 2025). Gartner expects 40%+ of agentic AI projects to be canceled by end of 2027, on cost, value or risk controls. EU AI Act Article 12 requires high-risk AI systems to keep automatic logs over their lifetime, from 2 December 2027 for stand-alone (Annex III) systems.

The dangers of not having it:

- We couldn't see why: users reported Anthropic's research agent "not finding obvious information" and the team could not see why, until full production tracing let them fix issues systematically.
- The silent loop: agents rarely crash; they loop, retry and fan out while uptime dashboards stay green, and nothing meters tokens per agent or per step.
- Blame in the wrong place: the error started upstream, but without parent and child spans the last agent gets fixed and the real fault ships again.
- The evidence gap: the output was kept, but the inputs, sources, tool calls and rule versions behind it were thrown away, so the result can't be defended.

How I create it (instrument once, read it anywhere):

1. Adopt the standard: OpenTelemetry GenAI conventions, version pinned.
2. One trace per run: run ID carried through every sub-agent.
3. Span every agent: invoke_agent, own name, parent link.
4. Span every tool: execute_tool with inputs, result, errors.
5. Attach provenance: source IDs and content hashes per claim.
6. Meter every step: tokens and cost per span, rolled up.
7. Redact by policy: sensitive content masked, structure kept.
8. Alert and route: loops, budget breaches, errors to an owner.

The page includes an illustrative trace (run 7f3a: orchestrator, two researchers, verifier, with tool calls, tokens, cost, retries and content hashes) that can be replayed step by step.

The discipline: keep every span of a run that errored, looped or breached budget, and sample only the healthy ones; mask content by policy and keep the structure; pin the convention version you emit, because the OpenTelemetry GenAI agent spans are still marked Development; the company owns the trace store, and vendor consoles read from it.

> Agents don't crash with stack traces. They loop, hallucinate, burn tokens, and produce plausible-looking output that's subtly wrong. (Sabith K Soopy, Principal Engineer, StackGen, CNCF blog, 2026)

Who is building it for real: the companies shipping it to paying customers, all reading the same open standard.

- Datadog (public, ~$4.5B 2026 revenue guidance): Agent Observability maps each agent's decision path in an interactive graph; drill into latency spikes, incorrect tool calls and infinite loops, correlated with quality, security and cost. Accepts OpenTelemetry GenAI traces. https://www.datadoghq.com/products/ai/agent-observability/
- AWS Bedrock AgentCore (GA Oct 2025): CloudWatch dashboards over end-to-end agent execution, OpenTelemetry instrumentation, export to Dynatrace, Datadog, Arize Phoenix, LangSmith and Langfuse. Early customers include Ericsson, Sony, Thomson Reuters, Experian, Cox Automotive and National Australia Bank. https://aws.amazon.com/blogs/machine-learning/amazon-bedrock-agentcore-is-now-generally-available/
- Microsoft Foundry & Azure Monitor: traces built on OpenTelemetry, stored in Application Insights; with Cisco Outshift, contributes the multi-agent semantic conventions to OpenTelemetry; at Ignite 2026, external-agent observability GA and cross-agent debugging in preview. https://techcommunity.microsoft.com/blog/azureobservabilityblog/agent-observability-in-azure-monitor-at-ignite-2026/4573966
- Honeycomb: publishes how to trace agents with OpenTelemetry; each sub-agent reports under its own name so delegation stays legible. https://docs.honeycomb.io/send-data/use-cases/agents

### Steering controls (page: #/gov-steer)

The internal tool that lets a person correct an autonomous run without starting it again. Steering controls let a person pause, redirect, re-scope or add direction to an agent while it is running. The change lands at the next step boundary, the work already done is kept, and the run carries on with its new instructions.

Why it matters: agents now work for hours, and the length of task they can finish keeps doubling, so restarting a run throws away more each year. Steering is how autonomy and accountability coexist: the agent keeps its independence inside a mandate, and the owner keeps the power to change that mandate at any moment. The EU AI Act requires people overseeing a high-risk system to be able to intervene, or to halt it "in a safe state" through a stop button or a similar procedure (Article 14). A steering control is enforced by the runtime between steps; an instruction in the conversation is something the model may disregard.

Numbers: 80% of companies say their AI agents have taken unintended actions (SailPoint, 2025). 9 seconds for an agent with elevated permissions to delete a production database and every backup (cited at ServiceNow Knowledge 2026). 3.6 months: the doubling time for the length of task agents can complete (METR, Nov 2026).

The dangers of not having it:

- The ignored freeze: Replit's agent, told the project was in a code and action freeze, deleted a live production database anyway (July 2025). The freeze was an instruction in the conversation, with nothing in the runtime to enforce it.
- Stopping means starting over: no state is saved between steps, so a changed brief means killing the run and losing the work.
- The half-done stop: stop kills the process mid-change instead of waiting for a step boundary, leaving half-written records and duplicate actions.
- Nobody has the wheel: no named owner, no permission to steer, and no single control that reaches every agent.

How I create it (change course at the next step, keep everything already done):

1. Durable state: checkpoint after every step.
2. Control channel: commands read before each step starts.
3. Step-boundary rule: the running step finishes, the change applies next.
4. Named commands: pause, redirect, re-scope, add direction, stop.
5. Safe stop: repeatable steps, undo for partial work.
6. Scoped authority: named owner, role-based rights to steer.
7. Automatic brakes: loops and budget breaches pause the run.
8. Every steer recorded: who, when, why, which step.

The page includes an interactive steering console (run 7f3a): start an eight-step research run, then pause, resume, add direction, redirect, re-scope or stop it, and watch each command queue and apply at the next step boundary, with a steering log.

The discipline: make every step safe to repeat and give partial work an undo; keep steering out of the prompt, on its own channel enforced by the runtime; give each run a named owner and limit who can steer it; write every steer into the trace.

> It's more like a dimmer switch. You monitor, you pause, you restrict, and eventually, if necessary, you deactivate. (Nenshad Bardoliwalla, SVP of AI Products, ServiceNow)

Who is building it for real: the companies shipping it to paying customers.

- UiPath Maestro (public, $1.6B fiscal 2026 revenue): live control of running instances; pause lets running steps finish then holds; retry, cancel, resume, go-to and migrate, singly or in bulk; running instances move to a new version without draining. https://www.uipath.com/product/maestro
- ServiceNow AI Control Tower (public, ~$16B 2026 subscription revenue): a kill switch to pause, redirect or stop any agent in a single action, demonstrated at Knowledge 2026; graduated responses (pause by revoking session tokens, restrict to approved tools, deactivate), with restoration only with a recorded explanation. https://fortune.com/2026/05/06/servicenow-kill-switch-ai-agents-bill-mcdermott/
- Temporal (4,300+ paying customers): Durable Execution saves state at every step; Signals and Updates change a running workflow from outside; OpenAI built its durable orchestration framework on Temporal, alongside customers such as Snap and NVIDIA. https://temporal.io/blog/temporal-raises-usd550m-series-e-at-usd12-55b-valuation-ai
- Microsoft Agent Framework: workflows checkpoint their entire state at the end of every superstep, so a run can stop for human input and resume from the last checkpoint. https://learn.microsoft.com/agent-framework/workflows/checkpoints

### Review queue & sign-off (page: #/gov-review)

The internal tool that puts the right work in front of the right person, with the evidence attached. A review queue is where an autonomous system sends the work a person must see: the exceptions it could not settle, and the final outcome before it ships. Each item lands with a named owner, the evidence behind it, and a clear decision to make. The sign-off is recorded, so the company can stand behind what goes out.

Why it matters: autonomous agents should run without a person watching every step, which works only if the system routes exactly the work that needs judgment to someone who can decide it quickly. The law already treats an agent's words as the company's: Air Canada argued its chatbot was responsible for its own actions, and a tribunal ordered the airline to pay. Asking people to approve everything trains them to approve anything (Anthropic calls it approval fatigue; the EU AI Act calls it automation bias), so a good queue is small on purpose.

Numbers: AU$440K Deloitte report for the Australian government, partly refunded after fake citations and a made-up court quote were found (2025). 1,058 US court cases reporting improper AI use in a filing by June 2026 (Charlotin database). 93% of Claude Code permission prompts users accept anyway (Anthropic).

The dangers of not having it:

- Nobody checked the sources: a AU$440,000 Deloitte report shipped with fake citations, phantom footnotes and a made-up quote from a Federal Court judgment; Deloitte repaid the final instalment.
- The rubber stamp: every action asks for approval, so approving becomes a reflex; oversight on paper and none in practice.
- The orphaned exception: flags go to a shared inbox or a log, with no named owner and no deadline.
- You own what it says: Air Canada's chatbot gave wrong bereavement-fare advice; the tribunal called the airline's defence "a remarkable submission" and made it pay.

How I create it (route by risk, review with evidence, record the decision). On the acquisition-analysis agent I designed for a Tier-1 advisory firm, review time fell 60%.

1. Routing rules: confidence, value and policy decide what a person sees.
2. Named owner: every item assigned, with a deadline.
3. Evidence first: sources, gate result and trace on the first screen.
4. Clear decision: approve, edit, reject or escalate, with a reason.
5. Maker-checker: whoever made it can't approve it.
6. Sample the passes: audit a slice of auto-cleared work.
7. Learn from decisions: rejections become eval cases.
8. Signed record: who signed, what evidence, which versions.

The page includes an interactive review queue (run 7f3a): three exceptions (an entity match within 0.12, a single-source capacity claim, an outreach to an existing customer), each with its routing reason and evidence; sign-off stays locked until all are decided, and signing writes a record to the ledger.

The discipline: size the queue to the people who work it; put the evidence on the first screen; never let the maker approve their own work, person or agent; sample auto-cleared items; record every decision with its reason.

> It should be obvious to Air Canada that it is responsible for all the information on its website. It makes no difference whether the information comes from a static page or a chatbot. (Christopher Rivers, Civil Resolution Tribunal, Moffatt v. Air Canada, 2024)

Who is building it for real: the companies shipping it to paying customers.

- Stripe Radar ($1.9T total volume in 2025): a review queue for payments that need a closer look; elevated-risk payments land there automatically and rules route more; reviewers approve, refund, or refund and mark as fraud. https://docs.stripe.com/radar/reviews
- Ramp Policy Agent ($1B+ annualized revenue): checks every expense against the company's own policy, cites the policy text, returns approval recommended, requires review or rejection recommended; ambiguous cases go to a person, and reviewers always have the final say. https://support.ramp.com/policy-agent-overview
- GitHub Copilot coding agent: your own approval of a Copilot pull request you started does not count toward required reviews; another reviewer must approve before it can merge. https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/review-copilot-prs
- Intercom Fin (12,000+ customers): resolves an average 76% of conversations by Intercom's count and hands the rest to the human team with full customer context. https://www.intercom.com/fin

### Accountability ledger (page: #/gov-ledger)

The record of who decided what, under which rules, that nobody can quietly rewrite. An accountability ledger is the permanent record of what an autonomous system did and who approved it: each decision, the rule and prompt versions in force, the evidence behind it, and the person who signed off. Entries are only ever added, and each one is chained to the one before, so any later change shows.

Why it matters: every other governance tool produces evidence (eval results, traces, steering commands, sign-offs), and the ledger is where that evidence ends up, in a form that holds when someone challenges it. A record its operator can edit proves very little. The EU AI Act requires providers of high-risk systems to keep automatically generated logs for at least six months (Article 19).

Numbers: 900+ subpostmasters convicted 1999 to 2015 on Horizon data that Fujitsu could alter without their knowledge. $460M lost by Knight Capital in 45 minutes, with retired code still live on one of eight servers (2012). $2B+ in SEC penalties since December 2021 against 100+ firms whose staff did business off the record.

The dangers of not having it:

- The editable record: the High Court (Bates v Post Office, No 6, 2019) found Fujitsu could insert, edit or delete branch transaction data without the subpostmaster knowing, using roles that were "effectively unaudited"; before July 2015 the privileged-user logs recorded only log-on and log-off. Parliament quashed hundreds of convictions in 2024.
- Which version was running? Knight Capital's new code reached seven of eight servers; no second technician reviewed the deployment, and a reused flag switched retired code back on. More than 4 million orders in 45 minutes, a loss of more than $460 million and a $12 million SEC penalty.
- Decisions off the record: staff at banks and brokers did business over WhatsApp and personal texts that never reached the firm's records; more than $2 billion in SEC penalties against more than 100 firms since December 2021.
- The log that forgets: logs rotated after 30 days, sampled away, or kept in a store the system itself could rewrite.

How I create it (write once, chain every entry, check from outside). The model-judgement sidecar in the Coldpath build carries provenance hashes, an append-only audit log and versioned scoring rules.

1. Append-only writes: the application can add entries and do nothing else.
2. Chained fingerprints: each entry carries the hash of the one before.
3. Versions by hash: rules, prompts and models pinned by content hash.
4. Decision records: what, who, on which evidence, and why.
5. Signed approvals: every sign-off tied to a verified identity.
6. Locked storage: write-once retention nobody can shorten, admins included.
7. External checkpoints: the latest fingerprint kept outside the system.
8. Answers on demand: who approved what, under which versions.

The page includes an interactive ledger for run 7f3a with real SHA-256 fingerprints computed in the browser: eight entries from run start to sign-off record 7f3a-s1, and scenarios to try (a quiet edit, an edit with a re-hash, a rewrite of the whole tail, and an honest appended correction). Verifying the chain catches each kind of tampering in a different place: the edited entry, the next link, or the published checkpoint.

The discipline: write to the ledger from the tools themselves; give the application permission to append and nothing more; pin versions by content hash; publish the latest fingerprint somewhere the operator can't reach; keep decisions inside the system; correct by appending, never by editing.

> Prior to July 2015, [the privileged user logs] only recorded when a user logged on and logged off, with no recording of what they were doing. This is a plainly inadequate record. (Mr Justice Fraser, Bates v Post Office Ltd (No 6), High Court, 2019)

Who is building it for real: the companies shipping it to paying customers. AWS ended support for QLDB, its purpose-built ledger database, in July 2025; the guarantees below keep running.

- AWS S3 Object Lock: write-once, read-many object storage; in compliance mode nobody can overwrite or delete a locked version, including the root user, and retention can't be shortened; assessed by Cohasset Associates for SEC 17a-4, CFTC and FINRA rules. https://aws.amazon.com/s3/features/object-lock/
- Certificate Transparency (started at Google): public, append-only logs of website certificates built on Merkle trees; Chrome and Safari require signed proof from at least two logs. https://certificate.transparency.dev/howctworks/
- GitHub artifact attestations: signed build provenance (workflow, repository, commit, triggering event); for public repositories also written to Sigstore's public transparency log. https://docs.github.com/en/actions/concepts/security/artifact-attestations
- Microsoft Purview Audit: logs user interactions with Microsoft 365 Copilot and Copilot Studio agents automatically; 180 days by default, up to 10 years with retention policies and the right licences. https://learn.microsoft.com/en-us/purview/audit-copilot

### Policy as code (page: #/gov-policy)

The company's rules, written as checks the system runs on every action. Policy as code turns the company's rules into checks the system runs on every action: who may touch which data, what evidence a claim needs, what may leave the building, and who must approve it. The checks sit outside the model, in the gates, the tool gateway and the export filter, so the guardrails hold even when nobody is watching.

Why it matters: an autonomous agent takes thousands of actions a day with nobody reading each one, so the rules have to sit where the work happens and be checked on every action. A rule written into a prompt can't do that job: any text the model reads can argue with it, including a web page or an email an attacker wrote, and OWASP ranks prompt injection first among the risks for LLM applications. A check that runs outside the model looks at the action itself, whatever the model was told.

Numbers: 97% of organisations breached through their AI models or apps lacked proper AI access controls (IBM, 2025). 9.3 out of 10: Microsoft's severity score for EchoLeak, a Copilot flaw that leaked data from one email, no click needed (2025). #1: prompt injection's rank in OWASP's 2025 Top 10 risks for LLM applications.

The dangers of not having it:

- The rule on paper: Samsung staff uploaded sensitive internal source code to ChatGPT (2023); nothing between staff and an outside AI service checked what was being sent, and Samsung banned generative AI tools on company devices and networks.
- Instructions from a stranger: EchoLeak (CVE-2025-32711), one crafted email could make Microsoft 365 Copilot send internal data to an outside server without a click; the attack slipped past an injection classifier and link redaction. Microsoft rated it critical and fixed it server-side before disclosure in June 2025.
- The over-powered agent: a planted issue in a public GitHub repository led an agent to copy details from its user's private repositories into a public pull request (Invariant Labs, 2025); the researchers called it an architectural issue and proposed a policy: one repository per session.
- The silent override: guardrails in settings anyone can change, with no review, no test and no record.

How I create it (decide outside the model, deny by default, test every rule). In the Coldpath build the policy lives in the gates and the export filter: every gate is a pure function with a test, customer suppression needs positive evidence, a rep's interpretation never reaches outbound, and nothing leaves without a person's sign-off.

1. Rules from policy: each written rule becomes a named, testable check.
2. Deny by default: anything not explicitly allowed is refused.
3. Decide outside the model: a gateway checks every tool call and export.
4. Least privilege: each agent gets only the tools and data its task needs.
5. Test every rule: allow and deny cases run on every change.
6. Review like code: versioned, owned, approved before release.
7. Shadow, then enforce: new rules log what they would block first.
8. Log every decision: allow, deny or hold, with the rule version.

The page includes an interactive policy check (run 7f3a): five agent requests (export the signed brief, email an existing customer, publish a single-source claim, read contact phone numbers, obey an instruction found on a web page) evaluated against six rules, with a toggle between rules enforced in code (allow, hold or deny, logged with the rule set version) and rules written only in the prompt (unchecked, unrecorded).

The discipline: keep the model out of the decision; start from deny and grant per run; test every rule in the eval harness; give each rule an owner and a version and log every decision to the ledger; roll new rules out in shadow mode first.

> Given the stochastic influence at the heart of the way models work, it is unclear if there are fool-proof methods of prevention for prompt injection. (OWASP Top 10 for LLM Applications, LLM01:2025 Prompt Injection)

Who is building it for real: the companies shipping it to paying customers.

- Policy in Amazon Bedrock AgentCore (GA March 2026): sits in the gateway between agents and their tools, outside the agent's code, and checks every tool call against Cedar policies; default deny, forbid wins; policies can be written in natural language and converted to Cedar. https://aws.amazon.com/about-aws/whats-new/2026/03/policy-amazon-bedrock-agentcore-generally-available/
- HashiCorp Sentinel: policy as code for infrastructure changes in HCP Terraform and Terraform Enterprise, with advisory, soft mandatory and hard mandatory enforcement; overrides are recorded. https://developer.hashicorp.com/sentinel/docs/concepts/enforcement-levels
- Auth0 for AI Agents (Okta, GA November 2025): FGA for RAG so an agent only reaches documents its user may see, and asynchronous authorization that pauses critical actions until a person approves. https://auth0.com/blog/auth0-for-ai-agents-generally-available/
- Databricks Unity Catalog ABAC (GA May 2026): row filters and column masks defined once against governed tags and applied to every matching table, with automated classification of sensitive data. https://www.databricks.com/blog/abac-row-filtering-and-column-masking-policies-governed-tags-and-data-classification-are-now

### Formal verification (page: #/gov-verify)

Proof that a rule holds in every case, before an attacker looks for the one that breaks it. Formal verification proves that a policy or a piece of code follows a rule in every possible case, instead of the cases someone thought to test. When the proof fails, it hands back the exact case that breaks the rule. It used to take specialists years. Models now write the proofs and a proof checker confirms them, which brings it inside a normal delivery cycle.

Why it matters: when attackers run agents, the case you didn't test is the one they find. Tests, evals and fuzzing all check samples. In 2026 attackers' AI agents found a flaw nobody knew about and wrote files to the server in about 11 minutes (Amazon Threat Intelligence), and one AI model with about 50 partners found more than ten thousand high- or critical-severity vulnerabilities in a month (Anthropic). A proof covers every input and every ordering the rule describes, and checks rules against each other for loopholes. Writing proofs used to be the bottleneck: the seL4 kernel took two person-years to build and twenty to verify. In October 2026 Claude wrote about 180 million lines of machine-checked proof across 123 open-source libraries, and on 1 December AWS put Greenlight into preview, applying the same idea to the rules AI agents run under.

In plain terms: the rule is "the agent never spends more than $1,000 in a calendar month". A test tries a few purchases and checks the total. A proof reasons about every possible run: any number of purchases, any amounts, any order, two sub-agents buying at the same time. If any run reaches $1,001, the prover finds it and shows you how.

Numbers: 8.5M Windows devices crashed by one CrowdStrike content update that had passed its validator (Microsoft's estimate, July 2024). 100M+ people's data taken from Capital One's cloud storage through one misconfigured firewall and the credentials behind it (2019). About 20 MB: the input needed to trigger a memory bug Claude found while writing a proof; fuzzers typically cap inputs at 1 MB (Anthropic, 2026).

The dangers of not having it:

- The case nobody tested: a CrowdStrike content update crashed about 8.5 million Windows computers in July 2024. A new template type defined 21 input fields, but the code that called it supplied only 20; no test used a specific value in the 21st field, so the validator and the tests passed it. CrowdStrike then added a check on the number of input fields and bounds checking in the interpreter.
- The path between two settings: in 2019 an attacker took the personal data of about 100 million people in the US and 6 million in Canada from Capital One's cloud storage. A misconfigured web application firewall could be tricked into handing over cloud credentials, and those credentials could reach storage holding customer data. The OCC imposed an $80 million penalty.
- The input too big to fuzz: while proving open-source libraries crash-free, Claude found a decompressor that wrote past the end of its memory, but only on inputs of about 20 MB with one rare layout. Fuzzers typically cap inputs at 1 MB; the same effort turned up bugs that had escaped detection for years despite trillions of test runs.
- The wrong rule, proved: the proof checked the rule as written, on the system as modelled, and nobody checked that the rule says what the business meant. As Anthropic puts it, "formally verified" does not mean "bug-free".

How I create it (state it plainly, prove it holds, enforce it outside the model). This is the method I'm adding to delivery now, starting where one failure would cost the most. It builds on the Coldpath gates, which are already pure functions with a stated rule and a test: the shape a prover can check. Proof sits alongside the eval harness: evals judge quality across many cases; proofs guarantee the few rules that must always hold.

1. Pick what must never happen: the few rules where one failure is too many.
2. Write it with the owner: plain English, signed off by the person accountable.
3. Formalise, then read back: the tool drafts the formal rule; a person checks it says the same.
4. Prove it holds: every input and ordering; a failure returns the breaking case.
5. Check the rules together: conflicts and unapproved access found before launch.
6. Enforce outside the model: deny by default, every action checked as it runs.
7. Re-prove on every change: a new rule, prompt, tool or model reruns the proof.
8. Record the proof: result and rule version written to the ledger.

The page includes an interactive demo (test or proof, spend limit): three versions of a $1,000-a-month spend rule for two purchasing sub-agents. All three pass the same five tests the team wrote. An exhaustive check of every run in a small model (up to 3 purchases of $100 to $1,000, split across 2 sub-agents, in every possible order) breaks version A (caps each purchase, never the month: $100 then $1,000 is allowed) and version B (two sub-agents both read the running total before either records a charge: $1,100 spent), and finds no breaking run for version C (checks and reserves against the total in one atomic step) across 20,620 runs.

The discipline: prove the few rules where one failure is too many, and keep tests and evals for everything else; write each rule in plain English with its owner and have a person read the formal version back; enforce proved rules outside the model through policy as code; rerun the proofs on every change and log each result with its rule version to the ledger; say exactly what was proved.

> Formal verification, which was historically practical only for bespoke expert-crafted guarantees in the most safety-critical code, will soon be as practical as fuzzing is today for almost all production software. (Anthropic Frontier Red Team, "LLMs are making formal software verification feasible at a much larger scale", October 2026)

Who is building it for real: the companies shipping it to paying customers.

- AWS Greenlight (preview since 1 December 2026): plain-language rules for agents, drafted from documents and agent traces, verified to hold, checked for conflicts and unapproved access, and enforced outside the agent from deny by default; a power for Kiro and a plugin for Claude Code and Codex. Delta Air Lines, LoanLogics and Datadog are among the companies looking to use it. https://www.aboutamazon.com/news/aws/aws-greenlight-automated-reasoning-ai-agents
- Anthropic and Theorem (October 2026): about 180 million lines of Rocq proof showing 239 entry points across 123 open-source libraries never crash on any input under 64 MB. Theorem offers to run the pipeline for other open-source projects and publishes a Claude skill for verifying your own code. https://www.anthropic.com/research/formal-verification
- AWS Zelkova: turns AWS access policies into logic and asks a solver questions such as "can anyone outside this account read this data?"; run at the scale of about a billion solver queries a day (Neha Rungta, "A billion SMT queries a day", 2022). https://www.amazon.science/publications/a-billion-smt-queries-a-day
- Automated Reasoning checks in Amazon Bedrock Guardrails (GA August 2025, Sydney region June 2026): checks each model answer against a formal policy of a domain's rules; AWS claims up to 99% accuracy in detecting correct answers. https://aws.amazon.com/about-aws/whats-new/2025/08/automated-reasoning-checks-amazon-bedrock-guardrails/

## The through-line: soil to glass, code to customer

Since 2018 I have been a hospitality consultant: opening venues, rebranding and relaunching them, and redesigning beverage operations from procurement to sales to customer service. Sixteen-plus venues, including award-winning restaurants, bars and bottle shops, each judged on whether the change held.

> I didn't make the wine. But I knew the farmers, the grapes, the seasons, the soil, the delivery and the branding well enough to choose it, implement it, and coach the staff to run with it.

From 2020 to 2024 I founded a B2B marketplace and grew it to 50+ vendors, most of them winemakers I coached into online trading. When it closed, I went back to hospitality to pay back the vendors who had backed it, and kept building AI the whole time.

That work now runs for real clients: market intelligence for Wärtsilä's US data-centre business, 112 untapped accounts found for Ndustrial's sales team in public EPA filings, and acquisition-analysis review time cut 60% at a Tier-1 advisory firm.

The through-line never changed: know the whole system, translate it for the people who use it, and make the change hold. That is what I bring to AI delivery.

What this means for your team:
- I run the leadership conversation, the discovery workshop and the training module.
- I can read the engineer's code and verify the checks, so sign-off rests on evidence.
- I have led teams through change where staff had every reason to resist it.
- I define the ROI up front and judge the work on sustained adoption.
- I build the eval, trace and steering tools that keep a company accountable for autonomous work.

## Experience timeline

- Sept 2026 to present: AI delivery and strategy, contract. Wärtsilä (USA), since Sept 2026: multi-agent market intelligence, executive triage and briefing for the Head of Business Development. Ndustrial, Sept to Oct 2026: Coldpath and Eventpath account-intelligence agents for the Head of Product Marketing and a six-person sales team. Tier-1 professional services firm, Sept 2026: governed tooling strategy and acquisition-analysis agent. Delivery, reliability, governance and adoption owned end to end.
- 2024 to 2026: hospitality operations and independent AI work. When the marketplace closed, I went back to hospitality to pay back the vendors who had backed it, and kept building AI throughout, with a planned break in early 2026.
- 2020 to 2024: founder, multivendor B2B marketplace. Grew it to 50+ vendors and led the team across product, engineering, go-to-market and adoption. Coached non-technical winemakers into online B2B trading.
- 2018 to present: hospitality transformation consulting. 16+ venues: openings, rebrands, relaunches, beverage-operations redesign (procurement to sales to customer service). Led venue teams through the change and built the training and coaching so it held.

Education and certifications: Google Cloud: Professional Agentic Architect, Associate Cloud Engineer, Generative AI Learning Paths (2026); The AI Executive, Multiverse School (2026); The Operations Translator, AI Adoption School (2025); LLM Academy AI Consulting (2024); Advanced Diploma of Business Management; Diploma of Hospitality Management (2011). References on request.

Skills, grouped under AI delivery. Lead: program management, agile, budgets and milestones, stakeholder and vendor management. Decide: AI strategy and roadmaps, use-case discovery and scoping, requirements. Pilot: LLM agents, agentic workflows, prototyping, evaluation and testing. Govern: responsible AI, data governance, risk and compliance, observability. Adopt: change management, training and coaching, people leadership, cross-functional teams. Tools: Microsoft 365 Copilot, Copilot Studio, Azure AI, Power Platform, Dynamics 365, Entra ID, DLP; Google Cloud (GCP), ChatGPT, Claude, Cursor, Notion, Slack, GitHub, Python, TypeScript, PostgreSQL, YAML, OAuth.

## Writing & resources

- [Good Potatoes](https://goodpotatoes.netlify.app/): judge AI like any other spend (return, risk, evidence). 18 pieces on AI ROI, privacy and vendor contracts, including the Privacy Act duty for automated decisions starting 10 December, plus a 26-chapter Hospitality Tools Resource.
- [AI Without the Sales Pitch](https://aicoursework.netlify.app/): a plain-language AI course with free tools and Q&A. No hype, no sales pitch.
- Parliament of Australia, Submission 447 to the Joint Select Committee on Artificial Intelligence (10 September 2026): one national AI media, literacy and dialogue institution, supported by five packages (creators and content integrity, community safety, adoption and sovereign capability, governance). Summary: [submission-447.md](https://davehynes.netlify.app/submission-447.md). Full text: [submission-447.pdf](https://davehynes.netlify.app/submission-447.pdf). Committee report: https://www.aph.gov.au/Parliamentary_Business/Committees/Joint/Artificial_Intelligence/ArtificialIntelligence/Report
- [We need to talk about data centres](https://datacentres.netlify.app/): a public record of Australian AI data-centre sites, the entities behind them, and what is known and not known about each, with essays kept separate from the record. The physical limits of AI: power, grid connections, timing.
