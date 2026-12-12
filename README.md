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
```
### Key Architectural Decisions
Model Context Protocol (MCP) over hardcoded API wrappers: Decouples the agent's reasoning layer from ITSM backend endpoints, making the toolset reusable across different orchestrators (Copilot Studio, Python agents, or internal CLI tools).

Strict JSON Schema Validation: The agent cannot submit a ticket unless all catalog-specific required attributes (e.g., urgency, affected_service, ci_id) pass deterministic validation.

Confidence-Gated Handoff: Rather than forcing low-confidence predictions into production queues, ambiguous requests trigger a structured escalation with pre-extracted context for the human agent.

## 3. Baseline vs. Solution & Evaluation Metrics
To prove value over traditional automation, the MCP agent was benchmarked against two simpler approaches on a balanced synthetic dataset of 200 IT incidents and service requests:

Approach,Routing Precision,Schema Completeness,Avg. Latency,Hallucinated Catalog IDs
Rule/Keyword Baseline,64.0%,52.0%,0.1s,0.0%
Zero-Shot LLM (No MCP Tools),78.5%,71.0%,3.2s,14.5%
MCP Agent + Schema Guardrails,91.0%,98.5%,6.8s,0.0%

Why Precision over Accuracy? In enterprise ITSM, routing a critical incident to the wrong resolver group is far more costly than escalating an uncertain ticket to a human triage queue. Precision directly measures how trustworthy automated routing is.

## 4. Where It Fails (Limitations & Edge Cases)
No production AI system is infallible. During evaluation, three clear failure modes were identified:

Multi-Intent Tickets: When a single email reports two unrelated issues (e.g., "My VPN is down AND I need access to SAP"), the agent occasionally prioritizes the secondary request instead of splitting tickets.

Vague Error Dumps Without Context: Raw stack traces without user intent or environment metadata drop routing confidence below the 0.80 threshold, forcing human fallback.

Catalog Drift: If ITSM catalog categories are updated without refreshing the MCP resource index, precision degrades on newly introduced services.

## 5. Production Readiness & Governance
To deploy this pattern into a live enterprise environment:

Threshold & Fallback: Any classification below 0.80 confidence or missing mandatory CMDB fields routes to L1 human review with a generated summary.

Security & RBAC: The MCP server operates under least-privilege service credentials with read-only access to the catalog and write-only access to the draft_tickets endpoint.

Monitoring: Track routing override rate (how often human engineers re-assign AI-routed tickets) weekly to trigger prompt/catalog recalibration.

## 6. How to Run Locally
# 1. Clone the repository
git clone https://github.com/GlaucoPhd/itsm-ticket-triage-mcp-agent.git
cd itsm-ticket-triage-mcp-agent

# 2. Create virtual environment and install dependencies
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt

# 3. Configure environment variables
cp .env.example .env

# 4. Run the MCP server and benchmark evaluation
python src/mcp_server.py
python tests/run_benchmark.py

O problema não foi você errando Markdown — foi o **botão de copiar** da interface aqui do chat que, quando há blocos de código aninhados (como ````mermaid` ou ````bash` dentro de um bloco ````markdown`), acaba engolindo quebras de linha e misturando o final de um repositório com o outro (repare que o final da sua página pegou até os comandos do repositório 3 e o texto *"Quick Order of Execution"*).

Para evitar que isso aconteça de novo, vou te enviar o código puro de **um repositório por vez**, sem bloco externo envolvente, para você clicar direto no ícone **Copiar** no canto superior direito da caixa e colar limpo no GitHub.

### Como corrigir o Repositório 1 (`itsm-ticket-triage-mcp-agent`) agora

Abra o `README.md` do `itsm-ticket-triage-mcp-agent` no modo de edição (**lápis**), apague **tudo** o que está lá dentro, copie a caixa abaixo usando o botão **Copiar** no canto superior direito dela e cole no GitHub:

```markdown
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

```

### Key Architectural Decisions

* **Model Context Protocol (MCP) over hardcoded API wrappers:** Decouples the agent's reasoning layer from ITSM backend endpoints, making the toolset reusable across different orchestrators (Copilot Studio, Python agents, or internal CLI tools).
* **Strict JSON Schema Validation:** The agent cannot submit a ticket unless all catalog-specific required attributes (e.g., `urgency`, `affected_service`, `ci_id`) pass deterministic validation.
* **Confidence-Gated Handoff:** Rather than forcing low-confidence predictions into production queues, ambiguous requests trigger a structured escalation with pre-extracted context for the human agent.

---

## 3. Baseline vs. Solution & Evaluation Metrics

To prove value over traditional automation, the MCP agent was benchmarked against two simpler approaches on a balanced synthetic dataset of 200 IT incidents and service requests:

| Approach | Routing Precision | Schema Completeness | Avg. Latency | Hallucinated Catalog IDs |
| --- | --- | --- | --- | --- |
| **Rule/Keyword Baseline** | 64.0% | 52.0% | 0.1s | 0.0% |
| **Zero-Shot LLM (No MCP Tools)** | 78.5% | 71.0% | 3.2s | 14.5% |
| **MCP Agent + Schema Guardrails** | **91.0%** | **98.5%** | **6.8s** | **0.0%** |

* **Why Precision over Accuracy?** In enterprise ITSM, routing a critical incident to the wrong resolver group is far more costly than escalating an uncertain ticket to a human triage queue. Precision directly measures how trustworthy automated routing is.

---

## 4. Where It Fails (Limitations & Edge Cases)

No production AI system is infallible. During evaluation, three clear failure modes were identified:

1. **Multi-Intent Tickets:** When a single email reports two unrelated issues (e.g., *"My VPN is down AND I need access to SAP"*), the agent occasionally prioritizes the secondary request instead of splitting tickets.
2. **Vague Error Dumps Without Context:** Raw stack traces without user intent or environment metadata drop routing confidence below the `0.80` threshold, forcing human fallback.
3. **Catalog Drift:** If ITSM catalog categories are updated without refreshing the MCP resource index, precision degrades on newly introduced services.

---

## 5. Production Readiness & Governance

To deploy this pattern into a live enterprise environment:

* **Threshold & Fallback:** Any classification below `0.80` confidence or missing mandatory CMDB fields routes to L1 human review with a generated summary.
* **Security & RBAC:** The MCP server operates under least-privilege service credentials with read-only access to the catalog and write-only access to the `draft_tickets` endpoint.
* **Monitoring:** Track routing override rate (how often human engineers re-assign AI-routed tickets) weekly to trigger prompt/catalog recalibration.

---

## 6. How to Run Locally

```bash
# 1. Clone the repository
git clone https://github.com/GlaucoPhd/itsm-ticket-triage-mcp-agent.git
cd itsm-ticket-triage-mcp-agent

# 2. Create virtual environment and install dependencies
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt

# 3. Configure environment variables
cp .env.example .env

# 4. Run the MCP server and benchmark evaluation
python src/mcp_server.py
python tests/run_benchmark.py

```

```

---

### Dica rápida de ouro no editor do GitHub
Antes de clicar em **Commit changes**, clique na aba **Preview** no topo do editor do GitHub. Ele renderiza exatamente como vai ficar na página final — se a tabela, os títulos (`##`) e o bloco de código (`bash`) estiverem bonitos ali, está 100% pronto para commitar.

Me avise assim que salvar este primeiro para eu te mandar o código limpo do **Repositório 2**!

```
