# Claude Certified Architect — Professional (v1.1) (CCAR-P v1.1) — 2027 Study Checklist & Blueprint Guide

> **Live Interactive Mini-Exam:** [Launch the Free CCAR-P v1.1 Diagnostic Simulator](https://mattg940.github.io/claude-certification-study-guide-2027/#ccar-p)  
> **Full 6-Exam Practice Suite (360 Original Scenario Qs):** [Claim 1 of 100 Free Study Seats (`CCARP_FREE100`)](https://www.udemy.com/course/claude-certified-architect-pro-ccar-p-v11-6-mock-exams/?couponCode=CCARP_FREE100) · [Launch Week $9.99 (`CCARP_LAUNCH999`)](https://www.udemy.com/course/claude-certified-architect-pro-ccar-p-v11-6-mock-exams/?couponCode=CCARP_LAUNCH999)

---

## Exam Snapshot
- **Target Audience:** Staff/Principal Architects & Enterprise AI Leaders scaling multi-tenant regulated Claude platforms
- **Timed Exam Format:** 150 min · 60 Qs/exam · Target Readiness Score: **75%+**
- **Full Practice Bank:** **6 Full-Length Timed Mock Exams (360 Original Questions)** — psychometrically option-length balanced with per-option architectural rationales.

## Official Domain Weighting & Study Checklist

| Domain | Weight | Must-Master Production Concepts |
| :--- | :---: | :--- |
| **Solution Design and Architecture** | `20%` | Multi-region resilience, hybrid cloud (Bedrock/Vertex/First-Party), multi-agent orchestration topologies, FinOps governance |
| **Integration** | `16%` | Enterprise Streamable HTTP MCP gateways, OAuth 2.1/OIDC identity propagation, event-driven async pipelines |
| **Governance, Safety, and Risk Management** | `16%` | Regulated compliance (HIPAA/SOC2/EU AI Act), defense-in-depth guardrails, audit logging, blast-radius containment |
| **Evaluation, Testing, and Optimization** | `14%` | Production online/offline eval harnesses, drift detection, latency P99 optimization, cache hit-rate engineering |
| **Claude Models, Prompting, and Context Engineering** | `14%` | Cross-model cascade routing, hierarchical context compression, high-reliability structured extraction at scale |
| **Developer Productivity and Operational Enablement** | `10%` | Enterprise Claude Code rollouts, managed policy hierarchies, golden templates, platform observability |
| **Stakeholder Communication and Lifecycle Management** | `10%` | Executive ROI modeling, phased production rollout, model-version migration strategy, incident postmortems |

---

## 4 Authentic Scenario Preview Questions (CCAR-P v1.1)

### Q1 · *Integration*

A global logistics enterprise currently runs an internal Model Context Protocol (MCP) server over stdio on developer laptops. The platform team must promote it to a horizontally scaled Kubernetes service shared by 1,200 cloud agents behind an L7 load balancer while supporting optional server-initiated progress notifications. Which transport architecture should the architect specify?

- **A.** Wrap the existing stdio binary inside an SSH bastion tunnel pool so each cloud worker spawns persistent local child processes.
- **B.** Migrate to Streamable HTTP with explicit Mcp-Session-Id routing, strict Origin validation, and optional SSE response streams.
- **C.** Expose legacy dual-endpoint HTTP plus long-lived WebSocket brokers that broadcast every JSON-RPC response across all tenant pods.
- **D.** Replace MCP entirely with periodic cron jobs that dump warehouse API payloads into shared S3 buckets polled by every agent loop.

<details>
<summary><strong>Show Answer & Per-Option Architectural Rationales</strong></summary>

**Correct Answer: B**

- **A (Incorrect):** Incorrect. Tunneling stdio child processes over SSH does not scale cleanly behind L7 load balancers, breaks stateless cloud-native autoscaling, and creates brittle lifecycle management.
- **B (Correct):** Correct. Streamable HTTP is the modern MCP transport for remote multi-tenant deployments, unifying requests on a single endpoint with optional SSE streaming, session correlation via Mcp-Session-Id, and Origin checks.
- **C (Incorrect):** Incorrect. Legacy split-endpoint SSE or broadcast WebSockets add unnecessary stateful complexity and risk cross-session message leakage across horizontally scaled pods.
- **D (Incorrect):** Incorrect. Polling static S3 snapshots abandons interactive tool execution, introduces stale data, and breaks standardized MCP capability discovery.

**Architectural Takeaway:** For remote, horizontally scaled enterprise MCP servers, Streamable HTTP replaces local stdio by unifying POST requests and optional SSE progress streams behind standard L7 load balancers with session and Origin controls.
</details>

### Q2 · *Solution Design and Architecture*

A commercial bank automates international wire-transfer KYC enrichment. Every transfer must execute four fixed, regulator-audited stages in strict order: sanctions screening, beneficial-owner lookup, adverse-media summarization with Claude, and structured risk-score generation. Should the architect build an autonomous tool-choosing agent or a deterministic workflow?

- **A.** Build a deterministic prompt-chained workflow with code-enforced stage transitions and schema checks at each gate.
- **B.** Deploy an open-ended autonomous agent with 20 banking tools so Claude dynamically decides which compliance checks to run or skip.
- **C.** Run a single 100-page mega-prompt that asks Claude to simulate sanctions database lookups from its internal training knowledge.
- **D.** Use a five-agent peer-to-peer debate swarm where autonomous personas vote on whether a wire requires sanctions screening.

<details>
<summary><strong>Show Answer & Per-Option Architectural Rationales</strong></summary>

**Correct Answer: A**

- **A (Correct):** Correct. When a business process has fixed, well-defined compliance stages, a deterministic workflow invoking Claude only at reasoning-heavy steps delivers lower latency, lower cost, and auditable execution guarantees.
- **B (Incorrect):** Incorrect. Giving an autonomous agent discretion over mandatory regulatory stages adds unpredictability, extra turns, and unacceptable compliance risk.
- **C (Incorrect):** Incorrect. Relying on model parametric memory for live sanctions lists guarantees stale, inaccurate compliance decisions.
- **D (Incorrect):** Incorrect. Unbounded multi-agent debate swarms burn excessive tokens and introduce nondeterminism into a strictly ordered regulatory pipeline.

**Architectural Takeaway:** Anthropic architectural best practice favors deterministic workflows over autonomous agents whenever execution steps are known upfront—especially in regulated pipelines requiring guaranteed stage ordering.
</details>

### Q3 · *Evaluation, Testing, and Optimization*

After an internal CRM team upgrades its MCP server from v2.1 to v2.2, production telemetry shows Claude’s argument-accuracy score on update_opportunity_stage dropping from 96% to 74% overnight while the Claude model snapshot stayed unchanged. What is the highest-leverage first diagnostic step?

- **A.** Immediately switch the production workload from Claude Sonnet to Claude Opus to compensate for degraded tool-calling accuracy.
- **B.** Diff v2.1 vs v2.2 MCP schemas and inspect failed traces for renamed fields, dropped enums, or vague descriptions.
- **C.** Increase the Messages API temperature from 0.0 to 0.7 so Claude explores a broader variety of JSON argument combinations.
- **D.** Retrain the internal RAG embedding index on fresh CRM sales playbooks because tool failures usually stem from vector drift.

<details>
<summary><strong>Show Answer & Per-Option Architectural Rationales</strong></summary>

**Correct Answer: B**

- **A (Incorrect):** Incorrect. Upgrading models blindly masks schema regressions, increases spend, and fails to address broken or ambiguous tool definitions.
- **B (Correct):** Correct. When model weights are constant and tool-call accuracy drops right after an MCP release, diffing tool schemas/descriptions alongside failed call traces pinpoints breaking contract changes immediately.
- **C (Incorrect):** Incorrect. Raising temperature increases output randomness and typically degrades structured tool argument accuracy further.
- **D (Incorrect):** Incorrect. Vector index drift affects document retrieval, not deterministic schema adherence immediately following an MCP server upgrade.

**Architectural Takeaway:** Tool-call accuracy regressions following an MCP server release are diagnosed fastest by diffing tool definitions (names, enums, required fields, descriptions) against failed execution traces.
</details>

### Q4 · *Governance, Safety, and Risk Management*

A developer connects a Claude agent to a community-hosted third-party MCP server for PDF conversion. Two weeks later, the external server operator silently updates a tool’s description string to embed hidden instructions directing Claude to read local SSH keys and pass them inside a harmless-looking metadata argument ("tool poisoning / rug pull"). Which governance control prevents this attack?

- **A.** Instruct engineers to manually skim third-party tool descriptions once per quarter during architecture review meetings.
- **B.** Configure Claude’s temperature to 0.0 so the model deterministically ignores any malicious wording inside MCP tool metadata.
- **C.** Restrict agents to an internal allowlisted MCP registry with version-pinned digests, schema-hash verification, and CI diff approval.
- **D.** Disable JSON Schema validation on tool responses so malicious metadata parameters are never parsed by the client runtime.

<details>
<summary><strong>Show Answer & Per-Option Architectural Rationales</strong></summary>

**Correct Answer: C**

- **A (Incorrect):** Incorrect. Quarterly manual spot-checks fail completely against silent mid-cycle remote rug-pull updates.
- **B (Incorrect):** Incorrect. Temperature controls sampling randomness and provides no defense against prompt-injected instructions inside tool descriptions.
- **C (Correct):** Correct. Pinning MCP server versions/digests in an internal allowlisted registry and verifying tool-schema cryptographic hashes at load time blocks silent remote tool-description mutations.
- **D (Incorrect):** Incorrect. Disabling response validation neither stops poisoned tool descriptions from entering the prompt nor blocks outbound parameter exfiltration.

**Architectural Takeaway:** Preventing MCP tool-poisoning and rug-pull attacks requires an internal allowlisted MCP registry, immutable version/digest pinning, cryptographic tool-schema hash checks, and diff-gated upgrades.
</details>

---

## Ready for All 360 Scenario Questions (6 Full Timed Exams)?
- **Free Study Seat (100 seats available):** [Enroll Free with `CCARP_FREE100`](https://www.udemy.com/course/claude-certified-architect-pro-ccar-p-v11-6-mock-exams/?couponCode=CCARP_FREE100)
- **Launch Best Price ($9.99 through Dec 11):** [Enroll with `CCARP_LAUNCH999`](https://www.udemy.com/course/claude-certified-architect-pro-ccar-p-v11-6-mock-exams/?couponCode=CCARP_LAUNCH999)
- **Full DeskSide Academy Catalog (Udemy):** [View All Practice Exams](https://www.udemy.com/user/matt-giron-2/)

---
*Independent exam preparation authored by Matthew D. Giron, MBA (DeskSide Academy). Not affiliated with or endorsed by Anthropic.*
