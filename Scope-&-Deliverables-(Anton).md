## Backend (Python + Flask)

### Scope

- Design and implement REST APIs (OpenAPI-first), Flask blueprints, request validation, rate-limiting, pagination, idempotency.
- Business logic layering (Clean/Hexagonal), service + repository abstractions, background jobs (Azure Functions).
- Data access: Azure Storage (Blobs & Tables): Blob for object storage (versioning, soft delete, lifecycle policies); Table for key–attribute entities with careful partition/row key design
- Security: input sanitization, output encoding, JWT/OIDC validation, RBAC/ABAC, secrets via Key Vault.
- Testing: unit, contract (pact), integration, e2e smoke test data factories.
- Deliverables: API spec (OpenAPI), service contracts, test suites + coverage reports, performance profile, runbooks.

### Deliverables

- OpenAPI specification and service contracts.
- Runbooks (operate/debug).
- Error response templates and API versioning guidelines.

## Azure Cloud Architecture

### Scope

- Resource topology: resource groups per env, naming/ tagging standard, hub-spoke networking, private endpoints/Private Link, NSGs.
- Platform services: Web Static App, App Service (potential AKS), Azure Storage (Blob, Table), Azure AI Factory (OpenAI models), Redis (Cache), Service Bus/Event Grid, Front Door/WAF, CDN.
- Identity & access: Entra ID (AAD), Managed Identities, least-privilege RBAC.
- Reliability: multi-AZ, backup/restore, DR plan with RPO/RTO, autoscaling.
- Deliverables: architecture diagram, environment matrix, DR plan, capacity plan.

### Deliverables

- Architecture diagram; environment matrix; capacity plan.
- DR plan with RPO/RTO targets.

## CI/CD & DevOps

### Scope

- Pipelines (GitHub Actions/Azure DevOps): build → test → scan → package → deploy (blue-green/canary).
- Quality gates: lint (black, isort, flake8), type checks (mypy), SAST/DAST/dep scanning, license checks.
- Release mgmt: semantic versioning, changelogs, feature flags, rollback playbook.
- Environment configuration, secrets/variables

### Deliverables 

- Pipeline YAMLs, artifact versioning policy.
- Release notes template, rollback + hotfix SOP.
- Security scan reports and SBOM per release.

## Observability & Operations

### Scope

- Logging (structured JSON), metrics (RED & USE), tracing (W3C tracecontext) via Azure Monitor + App Insights + Log Analytics.
- SLOs/SLA, alerting (paging/severity matrix), on-call rotation, incident response & post-mortems.
- Dashboards for engineering, SRE, and business, operations change log.

### Deliverables

- Dashboard set; SLO document; alert runbooks.
- Incident and postmortem templates; on-call policies.

Security & DSGVO/GDPR

- Privacy by design: data minimization, purpose limitation, EU-only processing, pseudonymization, encryption in transit (TLS 1.2+) & at rest (CMK where possible).
- Records: RoPA, DPIA, data-flow diagrams, retention schedule, deletion workflows, DSR (access/erasure/export) procedures ≤30 days.
- Vendor/Subprocessor assessments, SCCs if any data leaves EEA.
- Logging policy compliant with GDPR (no raw PII in logs), key rotation, vulnerability mgmt.
- Deliverables: DPIA, RoPA, TOMs, Data Retention Policy, DSR playbooks, Processor Agreements, security baseline.

Generative AI (Azure OpenAI)

- EU deployment region, network isolation, content filtering, prompt/response logging controls, PHI/PII redaction, cache policy.
- Eval harness: quality, safety, latency, cost per request. Offline test sets.
- Deliverables: model deployment spec, evaluation report, safety constraints, prompt library, fallback/abuse handling.

Documentation & Governance

- ADRs (architecture decisions), coding standards, "definition of done", API docs, onboarding guides, RACI for ops/incidents.

### Metrics & KPIs

Delivery & Quality

* Deployment frequency: target ≥ weekly to production.
* Lead time for change (commit→prod): p50 ≤ 1 day, p90 ≤ 3 days.
* Change failure rate: ≤ 15% (hotfix/rollback within SLO).
* Code coverage (critical modules): ≥ 80%; mutation score (if used): ≥ 60%.
* Defect escape rate: ≤ 10% of defects found in prod vs. pre-prod.

<details>

  <summary>Explanation</summary>

Deployment frequency (≥ weekly to prod)
- Measure: Count prod releases per period (e.g., per month).
- Why: Smaller, frequent releases reduce risk and speed feedback.

Lead time for change (commit→prod: p50 ≤ 1 day, p90 ≤ 3 days)
- Measure: Time from last commit of a change to its prod deploy; compute percentiles.
- Why: Indicates delivery speed.

Change failure rate (≤ 15%; hotfix/rollback within SLO)
- Measure: (Releases causing incidents/rollback/hotfix) ÷ (all releases) × 100%.
- Why: Captures quality of releases.

Code coverage—critical modules (≥ 80%)
- Measure: Executed lines/branches during tests ÷ total.
- Why: Lowers regression risk where it matters most.

Mutation score (if used: ≥ 60%)
- Measure: Killed mutations ÷ total mutations × 100%.
- Why: Tests’ effectiveness, not just breadth.

Defect escape rate (≤ 10%)
- Measure: Defects first discovered in prod ÷ (all discovered defects pre+post prod) × 100%.
- Why: Effectiveness of pre-prod QA.
  
</details>

Reliability & Performance

* Uptime (user-facing APIs): ≥ 99.9% monthly.
* Latency p95: API ≤ 300 ms (read), ≤ 700 ms (write) under N RPS (define N).
* Error rate p95: ≤ 0.5% 5xx; retry storms = 0.
* MTTR (sev-1): ≤ 60 min; MTTD: ≤ 5 min (alert to ack).

<details>

  <summary>Explanation</summary>

Uptime (user-facing APIs: ≥ 99.9% monthly)
- Measure: (Total time − downtime) ÷ total time for the month.
- Why: Core reliability signal.

Latency p95 (read ≤ 300 ms; write ≤ 700 ms under N RPS)
- Measure: 95th-percentile response time for read/write at defined load N.
- Why: Reflects experience for almost all users under real load.

Error rate p95 (≤ 0.5% 5xx; retry storms = 0)
- Measure: In each time bucket, 5xx ÷ all requests; take p95 across buckets.
- Why: Keeps server-side errors and cascading retries in check.

MTTR - Mean Time to Recovery/Repair (sev-1: ≤ 60 min)
- Measure: Avg (resolution time − incident start) for sev-1 incidents.
- Why: Speed of recovery.

MTTD - Mean Time to Detect (≤ 5 min: alert → ack)
- Measure: Avg (ack time − alert time).
- Why: Speed of detection/response.
  
</details>

Security & Compliance

* High/Critical vuln remediation: ≤ 7 days; Medium: ≤ 30 days.
* Secrets sprawl: 0 hard-coded secrets (scans pass).
* GDPR:
> * Completed DPIA/RoPA: 100% before go-live.
> * DSR response time: ≤ 30 days (target ≤ 7).
> * Data retention compliance: ≥ 98% (expired records purged on schedule).
> * PII in logs: 0 confirmed incidents/quarter.
* Access reviews (RBAC): 100% quarterly completion.

<details>

  <summary>Explanation</summary>

Uptime (user-facing APIs: ≥ 99.9% monthly)
- Measure: (Total time − downtime) ÷ total time for the month.
- Why: Core reliability signal.

Latency p95 (read ≤ 300 ms; write ≤ 700 ms under N RPS)
- Measure: 95th-percentile response time for read/write at defined load N.
- Why: Reflects experience for almost all users under real load.

Error rate p95 (≤ 0.5% 5xx; retry storms = 0)
- Measure: In each time bucket, 5xx ÷ all requests; take p95 across buckets.
- Why: Keeps server-side errors and cascading retries in check.

MTTR - Mean Time to Recovery/Repair (sev-1: ≤ 60 min)
- Measure: Avg (resolution time − incident start) for sev-1 incidents.
- Why: Speed of recovery.

</details>

FinOps / Cost

* Cost per 1k requests (backend+infra): tracked monthly with ±10% variance vs. budget.
* Idle resource waste: ≤ 5% of monthly spend.
* Autoscale efficiency (avg CPU 40–70%, memory 50–80% under load).

Observability & Process

* Alert quality: ≥ 80% actionable (low noise); false-positive ratio ≤ 20%.
* Post-mortems completed with actions: 100% for sev-1/2; action closure ≤ 30 days.
* Documentation freshness: key docs updated within 7 days of change.

AI-specific

* Content filter block rate vs. true positives: precision ≥ 0.9.
* Latency p95 (LLM endpoint): ≤ 10s for typical prompts.
* Cost per successful generation: tracked; variance ≤ ±15% vs. target.
* Offline eval pass rate on golden set: ≥ target threshold (define per use case).