# BUp People Technology Systems Map & Architecture Strategy

> **Role**: AI Automation Engineer Take-Home Exercise  
> **Author**: Engineering Candidate  
> **Date**: August 2026  
> **Deliverable**: Systems Map, Failure Mode Analysis, and Strategic Slice Selection  




---

## 4. Slice Selection & Strategic Engineering Rationale

We are asked to pick the highest-leverage slice among:
1. **Change Propagation**
2. **Cross-System Data Validation**
3. **Exception Monitoring**

### Our Selection: **Unified Change Propagation Engine with Integrated Pre-Flight Validation and SLA Gatekeeping**

#### Why This Slice Over Single-Purpose Alternatives?

| Slice Option | Impact | Downside if Built in Isolation |
| :--- | :--- | :--- |
| *Validation Only* | Catches address typos and missing fields | Cannot propagate start date updates or fix off-cycle hires when changes occur post-offer. |
| *Monitoring Only* | Alerts when hardware is late | Leaves People Ops to manually fix 5 different downstream systems under pressure. |
| **Unified Reconciliation & SLA Engine (Chosen)** | **Solves root-cause sync, blocks bad data pre-flight, and proactively monitors deadlines with AI escalation.** | Requires robust multi-system idempotency & canonical data modeling (which we engineered). |

### The Leverage Argument
By building an **Idempotent Reconciliation Engine** that incorporates **Pre-Flight Validation** and an **SLA Watchdog**, we address all three problem areas with one unified architecture:
- **Change Propagation**: Diffs target system states against the canonical model and issues deterministic, idempotent patch updates.
- **Data Validation**: Runs as the pre-flight gate before any mutation is applied to Workday, Okta, or ExpoIT.
- **Exception Watchdog**: Scans pending milestones against T-minus deadlines (7-day hardware lead time, background check clearance) and uses **Claude (via Model Context Protocol)** to intelligently draft fix instructions and resolve discrepancies.

---

## 5. Target State Architecture

```mermaid
flowchart LR
    subgraph Ingest["Event / Webhook Ingestion"]
        E1["Ashby Webhook"] 
        E2["Workday Event"] 
        E3["Manual Off-Cycle API"]
    end

    subgraph CoreEngine["Unified People Sync Engine"]
        V["1. Pre-Flight Data Quality Validator"]
        R["2. Idempotent State Reconciler"]
        A["3. Append-Only Cryptographic Audit Log"]
        G["4. SLA Gatekeeper & Watchdog"]
    end

    subgraph AI["Claude AI & MCP Gateway"]
        MCP["MCP Tool Server"]
        LLM["Claude Exception & Match Resolver"]
    end

    subgraph Egress["Target System Adapters"]
        W["Workday Adapter"]
        O["Okta/Lumos Adapter"]
        X["ExpoIT Hardware Adapter"]
        S["Slack Comms Adapter"]
        T["Cohort Tracker Adapter"]
    end

    Ingest --> V
    V -- "Passed" --> R
    V -- "Flagged" --> MCP
    R --> A
    R --> Egress
    G --> MCP
    MCP <--> LLM
    LLM --> S
```

---

## 6. Tooling & Platform Choices (Constraint Defense)

Per the constraint: *"Build with the tools we already have... If you truly believe a new tool is needed, name it and make the case."*

### Tools Leveraged:
- **Python / FastAPI**: Core lightweight backend execution layer (matching standard n8n / custom worker environments).
- **Claude & Model Context Protocol (MCP)**: Used as a precise agentic component for entity matching, data sanitization, and context-rich Slack escalation drafting—not as a black-box replacement for core deterministic business logic.
- **Slack / Webhooks**: Built-in alerting channel without introducing expensive third-party paging platforms.

### Tools Explicitly NOT Added (and Why):
1. **No new Enterprise iPaaS (e.g. Workato / MuleSoft)**: Our existing n8n, Zapier, and Python micro-services are more than sufficient when backed by an idempotent state machine. Adding Workato introduces $50k+ annual licensing without fixing underlying data governance.
2. **No Heavy Distributed Workflow Engine (e.g. Temporal)**: For onboarding syncs across 6 systems with low-latency requirement (< 10,000 hires/yr), lightweight Python async tasks with append-only audit persistence provide full reliability without Temporal cluster overhead.
