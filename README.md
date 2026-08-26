<div align="center">

# 🪝 Webhook Ingestion & Retry Mechanism Hub

**A resilient, self-healing webhook gateway** — ingest, verify, deliver, retry, and recover.
Built as part of **Lab 1: Requirements Engineering & UML Use-Case Modelling**

`PES2UG24AM053`

![Status](https://img.shields.io/badge/status-lab--submission-brightgreen)
![Domain](https://img.shields.io/badge/domain-DevTools%20%7C%20IT%20Ops-blueviolet)
![License](https://img.shields.io/badge/license-Apache%202.0-blue)
![Made with](https://img.shields.io/badge/made%20with-UML%20%2B%20☕-orange)

</div>

---

## 📖 Problem Statement — #49

> **A resilient webhook gateway** receiving third-party events, logging request payloads,
> delivering to internal services, and managing dead-letter queues with **exponential
> backoff retries**.

Modern systems live and die by their integrations — but third-party webhooks are
unreliable by nature: endpoints go down, networks flake, payloads get lost. This project
designs the **requirements and behavioral model** for a gateway that makes webhook
delivery *boringly reliable*: every event is logged, every failure is retried, and
nothing disappears without a trace.

**Target Stakeholders / Actors:** `Integration Developer` · `System Operator` · `Third-Party System` · `Internal Target Service`

---

## 🗂️ Repository Structure

```
.
├── Requirements_Table.docx      # 5 FRs + 2 NFRs — SRS-style table
├── usecase_diagram.pdf          # UML Use-Case Diagram (actors, «include»/«extend»)
├── UseCase_Flow.docx            # 1-page flow spec: UC-03/UC-04 (Forward + Retry)
└── README.md                    # you are here
```

---

## ⚙️ Functional Requirements (FR-001 → FR-005)

| ID | Description | Priority |
|----|-------------|----------|
| **FR-001** | Ingest inbound webhooks, forward payloads to target endpoints, and auto-retry failed deliveries using exponential backoff (1s, 2s, 4s, 8s). | 🔴 High |
| **FR-002** | Log every inbound webhook's payload, source, timestamp, and delivery status (pending / delivered / failed / dead-lettered). | 🔴 High |
| **FR-003** | Move a webhook to the **Dead-Letter Queue (DLQ)** after all 4 retry attempts are exhausted. | 🔴 High |
| **FR-004** | Allow a System Operator to manually **requeue** messages from the DLQ for redelivery. | 🟡 Medium |
| **FR-005** | Allow an Integration Developer to configure, per source, the target URL and **HMAC** shared secret. | 🟡 Medium |

## 🛡️ Non-Functional Requirements (NFR-001 → NFR-002)

| ID | Description | Priority |
|----|-------------|----------|
| **NFR-001** | Buffer inbound webhooks with **99.999% reliability** at up to **2,500 req/s**. | 🔴 High |
| **NFR-002** | Verify the **HMAC signature** of every inbound webhook before it's processed or persisted. | 🔴 High |

📄 Full table with acceptance criteria & rationale → [`Requirements_Table.docx`](./Requirements_Table.docx)

---

## 🧩 UML Use-Case Model

**System boundary:** `Webhook Gateway System`

| Actor | Role |
|-------|------|
| 🧑‍💻 Integration Developer | Configures webhook sources, endpoints & secrets |
| 🛠️ System Operator | Configures retry policy, monitors DLQ, requeues messages |
| 🌐 Third-Party System | Sends inbound webhook events |
| 🖥️ Internal Target Service | Receives forwarded payloads |

| Use Case | Relationship |
|----------|--------------|
| UC-01 Ingest Webhook | — |
| UC-02 Validate Payload | «include» of UC-01 |
| UC-03 Forward to Target Service | «include» of UC-01 |
| UC-04 Retry Failed Delivery | «extend» of UC-03 |
| UC-05 Manage Dead-Letter Queue | — |
| UC-06 Configure Retry Policy | — |
| UC-07 View Delivery Logs | — |
| UC-08 Manually Requeue Message | «extend» of UC-05 |

📐 Diagram → [`usecase_diagram.pdf`](./usecase_diagram.pdf)

---

## 🔁 Core Use-Case Flow — Forward Webhook with Retry (UC-03 / UC-04)

**Main Success Scenario**
1. Third-Party System `POST`s an event to the gateway.
2. Gateway validates the HMAC signature (UC-02, «include»).
3. Payload is persisted with status `Pending`.
4. Gateway looks up the configured target endpoint.
5. Payload is forwarded to the Internal Target Service.
6. Target Service returns `2xx` → status updated to `Delivered`. ✅

**Alternate Flow — Delivery Fails**
- Retries at **1s → 2s → 4s → 8s** (exponential backoff), up to 4 attempts.
- Success on any retry → resumes main flow.
- All 4 attempts fail → message moves to **DLQ**, marked `Dead-Lettered`, Operator notified. ☠️

📄 Full spec with pre/postconditions → [`UseCase_Flow.docx`](./UseCase_Flow.docx)

---

## 🎯 Learning Outcomes Demonstrated

- ✅ Writing testable, measurable FRs/NFRs
- ✅ Actor & use-case identification
- ✅ Correct UML syntax — associations, `«include»`, `«extend»`
- ✅ Main success + alternate flow specification
- ✅ SRS-style structured documentation

---

<div align="center">

**Author:** Dhruv Jagadeesh &nbsp;|&nbsp; **SRN:** `PES2UG24AM053`
Dept. of CSE, PES University

</div>
