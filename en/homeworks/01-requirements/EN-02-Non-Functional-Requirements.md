# Non-Functional Requirements

[Home](../00-main/EN-Home) · [Português](../../../tarefas/01-requisitos/02-Requisitos-Nao-Funcionais)

Non-functional requirements describe **how** the system must behave: performance, security, availability and compliance.

## Summary

| ID | Name | Type | Priority |
|---|---|---|---|
| RNF-001 | Agent Response Time | Performance | To be defined |
| RNF-002 | Real Data | Reliability | To be defined |
| RNF-003 | Data Privacy | Security | To be defined |
| RNF-004 | High Availability | Availability | To be defined |
| RNF-005 | Provider Fallback | Reliability | To be defined |
| RNF-006 | Scalability | Performance | To be defined |
| RNF-007 | Auditing and Telemetry | Observability | To be defined |
| RNF-008 | Mobile First | Usability | To be defined |
| RNF-009 | LGPD Compliance | Compliance | To be defined |
| RNF-010 | Chat Session Expiration | Security | To be defined |

## Details

### RNF-001: Agent Response Time

**Type:** Performance

The AI agent must answer the customer in at most 5 seconds.

### RNF-002: Real Data

**Type:** Reliability

The system must use real data as the basis for its information.

### RNF-003: Data Privacy

**Type:** Security

The system must restrict access to personal data according to the principle of least privilege.

### RNF-004: High Availability

**Type:** Availability

The system must be available 99.9% of the time over a 365-day period.

### RNF-005: Provider Fallback

**Type:** Reliability

The system must have a fallback mechanism in case the AI provider becomes unavailable.

### RNF-006: Scalability

**Type:** Performance

The system must support 10,000 concurrent users.

### RNF-007: Auditing and Telemetry

**Type:** Observability

The system must record logs for auditing and telemetry.

### RNF-008: Mobile First

**Type:** Usability

The interface must be mobile first.

### RNF-009: LGPD Compliance

**Type:** Compliance

The system must comply with the LGPD (Brazil's General Data Protection Law).

### RNF-010: Chat Session Expiration

**Type:** Security

Chat sessions with the AI agent must expire after 30 minutes of inactivity.