# Architecture

## System shape

`web/PWA → API → workflow service → Postgres + object storage → adapters → notification provider`

The system is a modular monolith first. Background jobs handle ingestion, validation, reporting, and notifications. Every external event is idempotent and every report keeps its input snapshot.

## Core data model

- **businesses**
- **owners**
- **consent_records**
- **documents**
- **extracted_transactions**
- **cashflow_metrics**
- **findings**
- **audit_versions**
- **lenders**
- **fit_rules**
- **referrals**

## Data flow and shadow paths

1. **Input:** authenticated upload, connector poll, or operator entry. Nil input is rejected; empty files enter a visible “needs data” state; upstream errors retry with backoff and alert after the third failure.
2. **Validate:** schema, freshness, ownership, duplicates, and units. Invalid rows are quarantined rather than silently dropped.
3. **Transform:** deterministic calculations produce a versioned result; AI output cannot overwrite source facts.
4. **Persist:** transaction plus immutable audit event. Conflicts use optimistic locking.
5. **Deliver:** UI and notification show freshness and confidence; delivery failures remain visible and retryable.

## AI strategy

OCR/extraction can use document AI; calculations are deterministic; narrative explanations are grounded in cited fields and reviewed by a qualified human.

## Security and operations

Tenant isolation, least-privilege connectors, encrypted storage, expiring download links, audit logs, deletion workflows, rate limits, and redaction by default. Metrics: ingestion success, freshness, queue lag, report latency, notification delivery, user corrections, and model citation coverage. Alerts page the operator only for customer-impacting failures.
