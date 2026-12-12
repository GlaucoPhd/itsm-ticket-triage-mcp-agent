# itsm-ticket-triage-mcp-agent
Automated ITSM ticket triage, catalog normalization, and structured escalation using Model Context Protocol (MCP) and deterministic guardrails.
# Automated ITSM Ticket Triage & Catalog Normalization via MCP

> **Headline Result:** Reduced simulated L1 ticket triage time from **~4 minutes to <12 seconds** while improving catalog routing precision from **64% (keyword baseline) to 91% (MCP agent + schema validation)** across 200 synthetic enterprise IT tickets.

---

## 1. The Business Problem & Context

In large enterprise IT environments, L1 service desk teams spend significant manual effort reading unstructured user requests, matching them against complex service catalogs, validating mandatory fields, and routing them to the correct resolver group. 

Misrouted tickets create SLA breaches, ping-pong escalations between support tiers, and unnecessary human handoffs. **The goal of this project is not just to classify text, but to enforce strict catalog normalization and safe tool execution before a ticket enters the ITSM queue.**

---

## 2. Architecture & Design Decisions

This architecture separates **reasoning (LLM)** from **enterprise system actions (MCP Server)** using standardized tool schemas and deterministic validation gates.

```mermaid
flowchart LR
    U[User Request / Unstructured Ticket] --> G[Input Sanitization & PII Masking]
    G --> A[Agent Orchestrator]
    A <-->|MCP Tool Calls| M[ITSM MCP Server]
    M --> T1[Tool: search_service_catalog]
    M --> T2[Tool: validate_mandatory_fields]
    M --> T3[Tool: create_normalized_ticket]
    T3 --> V{Confidence >= 0.80 & Schema Valid?}
    V -- Yes --> ITSM[(ITSM Queue / API)]
    V -- No --> H[Structured Human Handoff]
