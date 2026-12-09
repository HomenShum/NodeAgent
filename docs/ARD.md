# NodeAgent — Agent Requirement Document

**Decision:** Use the bounded room workflow when a question requires evidence from several surfaces and the result includes a reviewed model change or durable memo. For a single lookup or calculation, prefer the direct tool. **Status:** code-backed discovery draft; no new runtime run, live-provider sign-off, or product approval is implied. [Anthropic FDE method](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents)

## Problem, value, and current workflow
One room question can send a founder or analyst through chat, source documents, a spreadsheet, and a notebook. The manual baseline is to find the source, compare it with alternatives, update the cell with provenance, and write a supported memo. Measure median and tail time to a usable memo, unsupported claims, incorrect or repeated writes, and reviewer correction time. No measured manual baseline is checked in. The first audience is the engineer evaluating this loop on the scripted room.

## Scope and contract
- **Trigger/input:** one user question plus room context and available sources; optional caller-supplied model and proposed delta; optional clock for repeatability.
- **Output:** ranked sources, citation-bearing memo, optional model delta and explicit per-step state. Empty or low-confidence evidence is not a success.
- **Keep deterministic:** context caps, provenance formatting, spreadsheet version/conflict checks, job leases, journal deduplication, and evidence publication. Use a model for ambiguous synthesis only in explicitly configured adapters; the demo is scripted.
- **Not in scope:** external side effects, automatic irreversible edits, arbitrary tool access, or claiming that the browser demo is production multiplayer. The core version check is not a user-approval or authentication check; the integrating app owns both.

## Current architecture

```mermaid
flowchart LR
  A["Person / room prompt"] --> B["assistant-ui scripted demo or CLI"]
  B --> C["Bounded room context"]
  B --> D["Rank and synthesize supplied sources"]
  B --> E["Validate supplied spreadsheet delta"]
  D --> F["Cited notebook memo"]
  C --> G["Inline steps and session graph"]
  D --> G
  E --> G
  F --> G
```

```mermaid
flowchart TD
  A["Optional durable frame enqueued"] --> B["Claim job and lease"]
  B --> C{"Stored result for this job and frame?"}
  C -->|Yes| D["Replay verifier receipt"]
  C -->|No| E["Run bounded frame with policy context"]
  E --> F["Persist journal and receipt"]
  F --> G["Expose committed outcome"]
  E --> H["Surface partial or rejected work"]
```

The four-step demo and durable frame are distinct entry points. [Core loop](../src/features/node-agent/runtime/nodeAgentRuntime.ts) · [Durable ports](../src/features/node-agent/runtime/durableRuntime.ts) · [Recorded graph walkthrough](media/live-graph-rail.gif)

## Authority, security, and escalation
The caller scopes room, tenant and data, grants work permissions, and enforces egress and spend. Reject incompatible model versions and keep conflicts visible; a reviewer compares evidence and the proposed delta before any integration writes to production. Use only consented/redacted fixtures in evidence. Treat source text as data, never as policy. Send unsupported or contradictory findings to human review rather than producing certainty. Redact keys, personal records, and tool payloads before publishing traces. An integration that can't enforce these constraints must remain read-only.

## Evaluation and acceptance
| Gate | Reproduce or evidence | Proposed acceptance |
|---|---|---|
| No-key component and end-to-end | `npm test`, `npm run demo` | Correct trace, source choice, citation, delta/memo for canonical fixture |
| Durability | `npm run nodeagent:frame:smoke`, `npm run nodeagent:durable:smoke`, `npm run nodeagent:sqlite:smoke` | Replay same receipt after restart; no second execution or stale publication |
| User path | `npm run e2e:journey:mobile`, `npm run e2e:journey:keyboard` | A reader can inspect exact sources and failures; no clipped critical controls |
| Proposed live comparison | Match ordinary, missing-source and conflicting-source cases to manual baseline; score unseen cases independently | Zero permission or unauthorized canonical-write failures in sampled cases; agree quality, p95 latency and cost limits before shadow rollout |

A demo pass is not fresh provider evidence. Convex and live-provider smokes need scoped configuration; the latter can make provider calls. Recorded proof and limits are in [handoff](../HANDOFF.md); [runbook](DURABLE_RUNTIME.md).

## Rollout, owners, and unresolved risks
Repository maintainer owns local tests, dependency upkeep and docs; integration owner owns data boundaries, manual policy, budgets, support, and release sign-off. Proposed order: local replay → integration read-only shadow → compare blinded scores → enable scoped writes only with reviewer confirmation and a kill switch. Halt on unauthorized edits, source leakage, or persistent quality/cost drift; revert to manual work and preserve redacted receipts. Date and named approvers are TBD. Open gaps: live production baseline, conflicting-evidence holdout, production identity/authorization wiring, model availability and device coverage.
