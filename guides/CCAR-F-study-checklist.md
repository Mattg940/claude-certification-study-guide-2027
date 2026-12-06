# Claude Certified Architect — Foundations (CCAR-F / CCA-F) — 2027 Study Checklist & Blueprint Guide

> **Live Interactive Mini-Exam:** [Launch the Free CCAR-F / CCA-F Diagnostic Simulator](https://mattg940.github.io/claude-certification-study-guide-2027/#ccar-f)  
> **Full 6-Exam Practice Suite (360 Original Scenario Qs):** [Claim 1 of 100 Free Study Seats (`CCARF_FREE100`)](https://www.udemy.com/course/claude-certified-architect-ccar-f-cca-f-6-mock-exams/?couponCode=CCARF_FREE100) · [Launch Week $9.99 (`CCARF_LAUNCH999`)](https://www.udemy.com/course/claude-certified-architect-ccar-f-cca-f-6-mock-exams/?couponCode=CCARF_LAUNCH999)

---

## Exam Snapshot
- **Target Audience:** Solution Architects, Principal Engineers & Tech Leads designing production agentic systems
- **Timed Exam Format:** 120 min · 60 Qs/exam · Target Readiness Score: **72%+**
- **Full Practice Bank:** **6 Full-Length Timed Mock Exams (360 Original Questions)** — psychometrically option-length balanced with per-option architectural rationales.

## Official Domain Weighting & Study Checklist

| Domain | Weight | Must-Master Production Concepts |
| :--- | :---: | :--- |
| **Agentic Architecture & Orchestration** | `27%` | stop_reason state machines, hub-and-spoke subagents, workflows vs. autonomous loops, circuit breakers, human-in-the-loop gates |
| **Claude Code Configuration & Workflows** | `20%` | CLAUDE.md hierarchy, Managed Policy controls, PreToolUse/PostToolUse/Stop hooks, headless CI/CD (`claude -p --bare`), Git worktrees |
| **Prompt Engineering & Structured Output** | `20%` | XML delimiters, `output_config.format` JSON Schema, `strict: true` tool schemas, few-shot calibration, prompt injection defense |
| **Tool Design & MCP Integration** | `18%` | Atomic idempotent tools, stdio vs. Streamable HTTP MCP transports, `.mcp.json`, OAuth 2.1 tenant isolation, `isError: true` recovery |
| **Context Management & Reliability** | `15%` | Context rot mitigation, `/compact` vs. `/clear`, 5m vs. 1h prompt caching TTL break-even, Message Batches 50% stacking, 429/529 backoff |

---

## 4 Authentic Scenario Preview Questions (CCAR-F / CCA-F)

### Q1 · *Agentic Architecture & Orchestration*

A customer-support orchestration service calls the Claude Messages API with a 1,024-token max_tokens cap while invoking a ticket-update tool that accepts a lengthy markdown summary. In production, the API intermittently returns stop_reason: 'max_tokens' with a partially generated tool_use input block, and the orchestrator currently treats any non-'tool_use' stop_reason as a final user reply. What is the cleanest architectural fix?

- **A.** Treat stop_reason: 'max_tokens' as a completed assistant turn, run a regex JSON-repair parser on the partial tool_use payload, and forward any remaining prose to the customer.
- **B.** Branch explicitly on stop_reason: 'max_tokens', discard any partial tool_use block, and retry with a larger max_tokens cap or concise continuation.
- **C.** Set tool_choice to { type: 'none' } whenever response length passes 500 output tokens and fall back to storing the customer summary as a plain-text comment.
- **D.** Switch the Messages API call to stream: true because SSE streaming buffers complete tool_use JSON blocks beyond the max_tokens cap.

<details>
<summary><strong>Show Answer & Per-Option Architectural Rationales</strong></summary>

**Correct Answer: B**

- **A (Incorrect):** Incorrect. A response halted by max_tokens is truncated mid-generation; repairing partial JSON risks executing corrupted arguments and never represents a valid final user reply.
- **B (Correct):** Correct. Treating max_tokens as an explicit non-terminal state prevents executing truncated tool payloads and enables clean budget recovery or continuation.
- **C (Incorrect):** Incorrect. Disabling tool calls prevents the agent from executing structured ticket updates and fails to address max_tokens sizing.
- **D (Incorrect):** Incorrect. Streaming changes transport delivery via Server-Sent Events but enforces the exact same max_tokens truncation boundary.

**Architectural Takeaway:** In a production Claude Messages API loop, every stop_reason value requires dedicated state-machine handling; treating max_tokens as end_turn leads to truncated outputs or malformed tool execution.
</details>

### Q2 · *Claude Code Configuration & Workflows*

A newly onboarded platform team pastes a 900-line auto-generated directory listing, full TypeScript style guide, and complete API architecture summary into their root CLAUDE.md file. Over the next week, developers notice Claude Code repeatedly overlooks the exact single-file Vitest command and forgets not to copy patterns from src/legacy/. What is the primary cause and recommended fix?

- **A.** Wrap critical lines in the 900-line CLAUDE.md with uppercase IMPORTANT and MUST headers so transformer attention weights prioritize the Vitest and legacy rules.
- **B.** Partition the same 900 lines into ten numbered root markdown files (CLAUDE_01.md through CLAUDE_10.md) and paste them into each developer's opening session prompt via alias.
- **C.** Trim CLAUDE.md under ~200 lines to only non-discoverable essentials: exact test/lint commands, legacy pitfalls, and team conventions.
- **D.** Delete CLAUDE.md altogether and rely on developers typing custom Vitest invocations and src/legacy/ warnings manually at the start of every session.

<details>
<summary><strong>Show Answer & Per-Option Architectural Rationales</strong></summary>

**Correct Answer: C**

- **A (Incorrect):** Incorrect. Piling emphasis onto an oversized file causes over-application and does not resolve signal dilution across 900 lines.
- **B (Incorrect):** Incorrect. Splitting and pasting identical discoverable boilerplate into every session still exhausts the attention budget and creates maintenance drift.
- **C (Correct):** Correct. Because CLAUDE.md loads into every session, keeping it concise and limited to facts Claude cannot infer from code prevents critical rules from getting drowned out.
- **D (Incorrect):** Incorrect. Removing genuinely non-discoverable facts forces repeated rediscovery and causes teammates to repeat avoidable mistakes across sessions.

**Architectural Takeaway:** Because CLAUDE.md is loaded on every turn of every session, Anthropic recommends staying under ~200 lines and including only what Claude cannot quickly learn by reading the codebase itself.
</details>

### Q3 · *Prompt Engineering & Structured Output*

Two teams write system prompts for an enterprise support triage agent. Team A writes a 4,000-word brittle if-else decision tree trying to anticipate every phrasing variation; Team B writes two vague sentences ('Be a great support architect and handle tickets properly'). Both fail in production. What does Anthropic's context-engineering guidance call the target design zone between these extremes?

- **A.** Zero-instruction prompting, omitting the system prompt entirely so the model infers enterprise triage policies strictly from incoming customer messages.
- **B.** The 'right altitude' (Goldilocks zone): clear, structured guidance specific enough to steer reliably yet flexible via strong heuristics.
- **C.** Maximum token saturation, prepending a full-year archive of resolved customer support transcripts into the system prompt so the model memorizes every past edge case.
- **D.** Dynamic prompt rotation, alternating between Team A's exhaustive rulebook and Team B's minimal prompt across odd and even ticket requests to average out variance.

<details>
<summary><strong>Show Answer & Per-Option Architectural Rationales</strong></summary>

**Correct Answer: B**

- **A (Incorrect):** Incorrect. Omitting system guidance leaves the agent without domain boundaries, tone, or policy heuristics.
- **B (Correct):** Correct. Anthropic advises writing prompts at the right altitude—neither brittle hardcoded if-else trees nor overly vague assumptions of shared context.
- **C (Incorrect):** Incorrect. Dumping massive historical ticket logs into the system prompt causes context rot and explodes inference cost.
- **D (Incorrect):** Incorrect. Rotating flawed system prompts destroys KV prompt caching and introduces unpredictable routing behavior.

**Architectural Takeaway:** Effective system prompts sit at the 'right altitude': concise, well-structured sections (e.g., XML tags or Markdown headers) giving concrete heuristics rather than brittle if-else scripts or vague platitudes.
</details>

### Q4 · *Tool Design & MCP Integration*

An engineering team builds a custom desktop AI assistant acting as an MCP Host that connects simultaneously to three MCP Servers: a local Git filesystem server, a remote Sentry observability server, and a remote Postgres analytics server. According to the official MCP architecture specification, how does the Host manage connections to these three servers?

- **A.** The MCP Host instantiates a single shared MCP Client runtime that multiplexes Git, Sentry, and Postgres traffic over one aggregated STDIO process pipe.
- **B.** The three MCP Servers connect directly to one another in a peer-to-peer federation mesh and stream tool results straight to Claude without using an MCP Client.
- **C.** The MCP Host instantiates one dedicated MCP Client per server, each maintaining a 1:1 connection and exposing context back to the Host.
- **D.** The Claude Messages API hosts all three MCP Servers inside Anthropic's model runtime so no local Host client process is needed.

<details>
<summary><strong>Show Answer & Per-Option Architectural Rationales</strong></summary>

**Correct Answer: C**

- **A (Incorrect):** Incorrect. MCP does not multiplex multiple servers over a single client or STDIO pipe; each server gets its own dedicated client connection.
- **B (Incorrect):** Incorrect. MCP uses a strict client-server architecture mediated by the Host and per-server MCP Clients, not a server-to-server mesh.
- **C (Correct):** Correct. In MCP's participant model, the Host creates one dedicated MCP Client for each connected MCP Server (local STDIO or remote Streamable HTTP).
- **D (Incorrect):** Incorrect. MCP servers run locally or remotely outside model weights and communicate through the AI application's MCP Host and Clients.

**Architectural Takeaway:** MCP's participant model consists of the MCP Host (the AI application), one dedicated MCP Client per server connection, and each MCP Server providing context and actions.
</details>

---

## Ready for All 360 Scenario Questions (6 Full Timed Exams)?
- **Free Study Seat (100 seats available):** [Enroll Free with `CCARF_FREE100`](https://www.udemy.com/course/claude-certified-architect-ccar-f-cca-f-6-mock-exams/?couponCode=CCARF_FREE100)
- **Launch Best Price ($9.99 through Dec 11):** [Enroll with `CCARF_LAUNCH999`](https://www.udemy.com/course/claude-certified-architect-ccar-f-cca-f-6-mock-exams/?couponCode=CCARF_LAUNCH999)
- **Full DeskSide Academy Catalog (Udemy):** [View All Practice Exams](https://www.udemy.com/user/matt-giron-2/)

---
*Independent exam preparation authored by Matthew D. Giron, MBA (DeskSide Academy). Not affiliated with or endorsed by Anthropic.*
