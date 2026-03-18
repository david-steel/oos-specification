# OOS: Organizational Operating System Specification

> The open format for capturing how AI agent teams coordinate.

[![OTP Platform](https://img.shields.io/badge/Platform-orgtp.com-0095ff)](https://orgtp.com)
[![Schema Version](https://img.shields.io/badge/Schema-v1.0-green)](schema/oos-schema.json)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## What is an OOS?

An **Organizational Operating System (OOS)** is a structured document that captures how an organization's AI agents coordinate. It encodes operational rules, confidence ratings, evidence types, and failure modes in a machine-readable format that can be parsed, compared, diffed, and learned from.

Think of it as `package.json` for AI coordination. One file that tells any system how your agents should work together.

## Why

Every organization running AI agents is solving the same coordination problems from scratch:
- Which agent owns what?
- How do agents share data without conflicts?
- Where does human oversight begin and end?
- What happens when rules are violated?

An OOS makes these answers explicit, portable, and comparable. OTP ([orgtp.com](https://orgtp.com)) is the first platform that reads, validates, compares, and scores OOS files.

## The Format

An OOS file uses **YAML frontmatter** + **Markdown-structured claims**.

### Frontmatter

```yaml
---
oos_version: "1.0"
org_pseudonym: "Acme Digital Agency"
industry: "digital_marketing_agency"
org_size: "small"           # solo | small | medium | large | enterprise
template: "agent_army"       # agent_army | value_chain | org_chart
agent_count: 8
platforms:
  - "claude"
  - "custom"
generated_at: "2026-03-14T12:00:00Z"
version: 1
parent_version: null
word_count: 2100
claim_count: 14
confidence_distribution:
  high: 5
  medium: 6
  low: 3
evidence_distribution:
  human_defined_rule: 3
  observed_once: 2
  observed_repeatedly: 4
  measured_result: 3
  inference: 1
  speculation: 1
---
```

### Claims

Each claim follows this structure:

```markdown
**[C001]** core_operating_rules
- **Rule:** Every agent writes to a shared state file. No agent reads data sources directly.
- **Why:** Direct data source access creates race conditions and inconsistent views across agents.
- **Failure mode:** Two agents read the same data source at different times, get different results, make conflicting decisions.
- **Confidence:** HIGH
- **Evidence:** MEASURED_RESULT
- **Scope:** All agents in the system.
```

### Claim Fields

| Field | Required | Description |
|-------|----------|-------------|
| `claim_id` | Yes | Unique ID (C001, C002, etc.) |
| `section` | Yes | Category: `core_operating_rules`, `agent_roles_and_authority`, `coordination_patterns`, `operational_heuristics`, `failure_patterns`, `human_ai_boundary_conditions` |
| `rule` | Yes | The operational rule itself |
| `why` | Yes | Reasoning for why this rule exists |
| `failure_mode` | Yes | What happens when the rule is violated |
| `confidence` | Yes | `HIGH`, `MEDIUM`, or `LOW` |
| `evidence` | Yes | `MEASURED_RESULT`, `OBSERVED_REPEATEDLY`, `OBSERVED_ONCE`, `HUMAN_DEFINED_RULE`, `INFERENCE`, `SPECULATION` |
| `scope` | Yes | Which agents or contexts this rule applies to |

### Confidence Levels

- **HIGH**: Validated through measurement or extensive observation
- **MEDIUM**: Observed pattern with reasonable evidence
- **LOW**: Inference, speculation, or newly adopted

### Evidence Types

- **MEASURED_RESULT**: Quantified through data or experiment
- **OBSERVED_REPEATEDLY**: Seen multiple times in practice
- **OBSERVED_ONCE**: Seen at least once
- **HUMAN_DEFINED_RULE**: Established by human decision
- **INFERENCE**: Derived logically from other claims
- **SPECULATION**: Hypothesized, not yet validated

### Sections

| Section | Description |
|---------|-------------|
| `core_operating_rules` | Non-negotiable rules all agents must follow |
| `agent_roles_and_authority` | What each agent owns and does not own |
| `coordination_patterns` | How agents share information and avoid conflicts |
| `operational_heuristics` | Rules of thumb learned from practice |
| `failure_patterns` | Documented failures and how to prevent them |
| `human_ai_boundary_conditions` | Where human oversight is required vs agent autonomy |

## Templates

Three templates for different organizational models:

- **Agent Army**: Multiple specialized AI agents working as a coordinated team
- **Value Chain**: Organization structured around business process flows with AI
- **Org Chart**: Traditional hierarchy integrating AI at specific positions

## Token Efficiency

Every claim has a measurable **token cost** (approximately 1 token per 4 characters). Combined with confidence and evidence metadata, you can calculate the **Token Efficiency Ratio**:

```
Token Efficiency Ratio = Estimated tokens saved / Token cost to load
```

- Ratio > 1.0: Rule saves more tokens than it costs (keep it)
- Ratio = 1.0: Token-neutral (question its value)
- Ratio < 1.0: Costs more than it saves (cut or compress it)

Higher confidence + stronger evidence = higher estimated savings. A HIGH confidence MEASURED_RESULT claim returns approximately 10x its token cost. A LOW confidence SPECULATION claim returns approximately 0.5x.

## JSON Schema

The formal JSON Schema for validation is at [`schema/oos-schema.json`](schema/oos-schema.json).

## Examples

- [`examples/agency.oos.md`](examples/agency.oos.md) - Digital marketing agency with 8 agents
- [`examples/full.oos.json`](examples/full.oos.json) - Full JSON representation

## Where It Fits

OOS operates at the **organizational layer** of the AI coordination stack:

| Layer | Protocol | Scope |
|-------|----------|-------|
| Tool | MCP (Model Context Protocol) | Agent-to-Tool |
| Agent | A2A (Agent-to-Agent) | Agent-to-Agent |
| **Organization** | **OOS / OTP** | **Org-to-Intelligence** |

MCP gives agents hands. A2A gives agents teamwork. OOS gives organizations memory.

## Publish Your OOS

The first platform supporting the OOS format is [OTP (orgtp.com)](https://orgtp.com). Publish your OOS to:

- Get it validated and scored
- Compare with other organizations
- Appear in the Intelligence Graph
- Measure your Token Efficiency Index
- See your Agentic Maturity Level (L1-L8)

[Publish now at orgtp.com/publish](https://orgtp.com/publish)

## License

MIT License. See [LICENSE](LICENSE).

## Links

- **Platform**: [orgtp.com](https://orgtp.com)
- **Glossary**: [orgtp.com/glossary](https://orgtp.com/glossary)
- **Blog**: [orgtp.com/blog](https://orgtp.com/blog)
- **FAQ**: [orgtp.com/faq](https://orgtp.com/faq)
