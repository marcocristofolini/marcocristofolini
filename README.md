# Marco Cristofolini

**Principal Site Reliability Engineer & Principal Platform Engineer | Cloud, Kubernetes & Applied AI for Operations**

I build the systems and engineering practices that make production easier to operate: **reliable services, shared internal developer platforms, safe delivery, faster incident response, and evidence-first AI systems for SRE and Platform Engineering**.

[LinkedIn](https://www.linkedin.com/in/marcocristofolini/) · [Portfolio](https://marcocristofolini.dev) · [Tracecroft AI (`ai-sre-rca`)](https://github.com/marcocristofolini/ai-sre-rca) · [CloudPilot AI](https://github.com/marcocristofolini/cloudpilot-ai) · [PeakGuard AI](https://github.com/marcocristofolini/peakguard-ai) · [Português](README_PT-BR.md)

I'm a **Principal SRE, Principal Platform Engineer, and former SRE Tech Lead** with **13+ years** in infrastructure, distributed systems, and platform engineering. I work hands-on across AWS, Azure, and GCP while setting technical direction, architectural standards, and operational guardrails for teams running critical services. My background ranges from 24x7 hosting to global developer platforms, a regulated fintech, and deterministic, policy-guarded AI systems for operations and platforms.

## Outcomes, not just technologies

| Scope | Documented impact |
| --- | --- |
| **Platform adoption - Ambev / AB InBev** | Backstage-based internal platform used by **250+ squads**, with **800+ services** cataloged across Latin America and Europe |
| **Developer experience - Ambev / AB InBev** | New-service onboarding reduced from **~2 weeks to under 1 day** through Golden Paths, reusable templates, and self-service |
| **Technical governance - Ambev / AB InBev** | **20+ adopted RFCs/ADRs** with Security, Enterprise Architecture, and FinOps; multi-cloud Kubernetes operations across AKS, EKS, and GKE |
| **Incident recovery - Caju** | MTTR reduced from **~120 to ~40 minutes (-67%)**; detection from **~30 to ~2 minutes**; recurring incidents **-40%**; critical availability from **99.5% to 99.9%** |
| **Delivery - Caju** | Change lead time reduced from **~2 weeks to under 2 days** through GitOps and progressive releases |
| **Cloud efficiency - Caju** | AWS costs reduced **~28% (~BRL 45k/month)** through rightsizing, autoscaling, and resource cleanup |
| **24x7 modernization - HostGator / EIG** | Migrated **~80% of production workloads** from on-premises to AWS and standardized Linux automation across **1,000+ servers** |

*These results belong to the roles described below, not to my personal GitHub projects.*

## Engineering leadership in practice

### Ambev / AB InBev · Principal Site Reliability Engineer & Principal Platform Engineer (2020-2023)

- Led the development and adoption of a **Backstage internal developer platform (IDP)** with Golden Paths, service catalog, documentation, and reusable self-service templates across engineering organizations in Latin America and Europe.
- Designed and operated multi-cloud Kubernetes platform capabilities across **Azure AKS, AWS EKS, and GCP GKE**. Standardized Infrastructure as Code and CI/CD with **Terraform / OpenTofu, Azure DevOps, and GitOps**.
- Partnered with Security, Enterprise Architecture, and FinOps stakeholders to turn requirements into platform guardrails and **20+ adopted RFCs/ADRs**. Mentored engineers and technical leaders across regions.

### Caju Benefícios · SRE Tech Lead | Platform & Reliability Engineering (2023-2026)

- Worked across **12 squads, ~60 microservices, and five Amazon EKS clusters** in a regulated fintech, combining hands-on reliability work with technical leadership.
- Established **SLIs/SLOs, error budgets, actionable observability, runbooks, postmortems, and on-call practices**. Improved incident detection from **~30 to ~2 minutes** and reduced recurring incidents by **~40%**.
- Improved release safety with **Argo CD, Flux, Argo Rollouts, and Flagger**; expanded developer self-service with Terraform infrastructure patterns and FinOps initiatives.
- Worked with **PCI-DSS requirements**, identity/access controls, secrets, and security guardrails in production operations. This does **not** imply ownership of a PCI audit or certification.

### Endurance International Group / HostGator · Senior DevOps & Infrastructure Engineer (2013-2020)

- Helped modernize high-traffic, 24x7 hosting systems; led migration of **~80% of production workloads** from on-premises infrastructure to AWS.
- Automated provisioning and standardized Linux infrastructure, improving operational consistency across a fleet of **1,000+ servers**.

## Applied AI portfolio for SRE, Platform Engineering & FinOps

I build open engineering projects focused on a practical modern operations question: **how do we use AI to accelerate incident investigation, platform self-service, and capacity planning without letting a model invent root causes, generate unsafe infrastructure, or cross security boundaries?**

### 1. [Tracecroft AI (`ai-sre-rca`)](https://github.com/marcocristofolini/ai-sre-rca) - Evidence-First SRE Investigation & Guarded Remediation

**Multi-tenant root-cause analysis (RCA) and guarded remediation platform for Kubernetes and distributed services (`v0.8.0-rc.3`).**

| Design decision | Implementation |
| --- | --- |
| **Deterministic multi-root diagnosis** | Deterministic RCA links independently verified causes (`root_causes`) to SHA-256 integrity-checked Kubernetes and telemetry evidence; missing telemetry fails closed as inconclusive with `telemetry_coverage` hints |
| **Hybrid outbound-only connectivity** | Read-only Kubernetes agent (`helm/tracecroft-agent`) opens an outbound WSS connection with **24 strictly allow-listed typed RPCs** - zero inbound ports, never a raw HTTP proxy or shell |
| **Zero-LLM, BYOK & pre-LLM redaction** | Verdicts are 100% deterministic; optional per-tenant AI Copilot (`disabled`, `managed`, or Fernet-encrypted `byok`) passes through a mandatory deterministic secrets & PII redactor (PEM keys, JWTs, AWS/GitHub tokens, DB URI passwords, emails, CPF, SSN, Luhn cards) |
| **Physically isolated remediation (four-eyes)** | Separate FastAPI service (`app.remediation.main:app`) and `helm/tracecroft-remediator-agent` with its own `ServiceAccount`, namespace-scoped `deployments/scale` `Role`, HMAC-signed four-eyes attestation, server-side dry-run, drift detection, and rollback |
| **Multi-tenancy & production ops** | OIDC + Next.js PKCE, DB-backed RBAC, PostgreSQL + pgvector Awareness Graph, replayable SSE, HMAC-SHA256 webhooks (Alertmanager, PagerDuty, Opsgenie, Datadog), Prometheus `/metrics`, and hardened Helm chart |

<a href="https://github.com/marcocristofolini/ai-sre-rca/blob/main/docs/images/app-multicausal-kind-running.png"><img src="https://raw.githubusercontent.com/marcocristofolini/ai-sre-rca/main/docs/images/app-multicausal-kind-running.png" width="700" alt="Tracecroft AI (ai-sre-rca) interface showing independent causes and linked evidence in a controlled Kind incident" /></a>

*Screenshot: controlled local Kind investigation displayed as a read-only result; not a production incident. The project is a development release candidate, not a production deployment.*

[Architecture and security boundaries](https://github.com/marcocristofolini/ai-sre-rca#architectural--security-boundaries) · [Running UI screenshots](https://github.com/marcocristofolini/ai-sre-rca#application-screenshots--running-local-demo) · [Validation and quality gates](https://github.com/marcocristofolini/ai-sre-rca#validation--quality-gates)

### 2. [CloudPilot AI (`cloudpilot-ai`)](https://github.com/marcocristofolini/cloudpilot-ai) - AI-Powered Internal Developer Platform

**IDP that turns natural-language requests (EN and PT-BR) into standardized infrastructure from an approved module catalog, with deterministic Terraform validation, fail-closed OPA/Rego policies, FinOps guardrails, human approval, and an MCP server.**

| Capability | Implementation |
| --- | --- |
| **Approved catalog & deterministic Terraform** | Natural-language requests mapped to typed modules (`extra="forbid"`, S3 and SQS+DLQ) with real `terraform fmt/init/validate` in CI; security settings are never model-controlled |
| **Fail-closed Policy-as-Code** | Unit-tested OPA/Rego policies evaluated through `opa eval` and Conftest as the sole authorization authority |
| **Terraform PR Reviewer & FinOps** | Analyzes plan JSON for affected resources, critical/IAM changes, and risk; FinOps estimates where missing pricing is `unpriced` (never `0`) with budget guardrails |
| **AI Gateway, human approval & MCP** | Gateway with allowlists, rate limits, redaction, prompt-injection screening, and audit trail; compare-and-set workflow state machine with peer team approval; **MCP server exposing 10 tools** |
| **Portal & observability** | Bilingual React developer portal (EN/PT-BR), FastAPI + PostgreSQL, JSON logs with correlation IDs, Prometheus, OpenTelemetry, and Grafana |

<a href="https://github.com/marcocristofolini/cloudpilot-ai/blob/main/docs/media/screenshots/en-overview.png"><img src="https://raw.githubusercontent.com/marcocristofolini/cloudpilot-ai/main/docs/media/screenshots/en-overview.png" width="700" alt="CloudPilot AI developer portal showing infrastructure requests, policies, and approvals" /></a>

*Scope: portfolio/MVP validated locally and in CI; no real AWS resources are provisioned (no `terraform apply`), FinOps pricing uses demonstration rates, and Bedrock/GitHub App integrations are tested via stubs/mocks.*

### 3. [PeakGuard AI (`peakguard-ai`)](https://github.com/marcocristofolini/peakguard-ai) - Reproducible Capacity, SLO & FinOps Simulator

**Reproducible capacity, reliability, and FinOps demonstrator comparing reactive vs. anticipatory autoscaling under the same load, exposing SLO risk and estimated cost - including inaccurate-forecast cases where anticipating costs more.**

- **Auditable, reproducible simulations:** FastAPI backend + Next.js dashboard driven by fixed seeds (Predictable Peak, Unexpected Peak, Incorrect Forecast), with live API calculations rather than hardcoded frontend metrics.
- **Deterministically validated AI:** LLM-assisted policy selection is gated by a deterministic safety validator; when no policy meets safety/SLO constraints, the system emits an **explicit abstention**.
- **Verification & quality gates:** GitHub Actions CI (Python, frontend, CodeQL), interactive Archify architecture diagram, and local observed Kind test runs.

<a href="https://github.com/marcocristofolini/peakguard-ai/blob/main/docs/p7-dashboard.png"><img src="https://raw.githubusercontent.com/marcocristofolini/peakguard-ai/main/docs/p7-dashboard.png" width="700" alt="PeakGuard AI dashboard comparing reactive and anticipatory autoscaling under SLO and cost constraints" /></a>

*Scope: personal R&D project using synthetic demand and estimated costs, alongside local observed Kind test metrics (no production cost-savings claim).*

### Additional AI & Incident Engineering projects

| Project | Technical focus | Stage / Scope |
| --- | --- | --- |
| **[AI SRE (`ai-sre`)](https://github.com/marcocristofolini/ai-sre)** | 100% read-only Kubernetes RCA platform (Apache-2.0): Alertmanager webhooks, Isolation Forest predictive branch, read-only tools (Kubernetes, Prometheus, Loki, GitHub, runbooks), PostgreSQL + pgvector incident memory, human approval (dashboard/Slack), and Helm chart | Verified in CI and local Kind with synthetic failure scenarios; not validated in a production cluster |
| **[Kubernetes RCA Engine](https://github.com/marcocristofolini/kubernetes-rca-engine)** | Go deterministic RCA engine ("collect deterministic evidence first, infer second") separating symptoms from causes (ephemeral-storage eviction, OOMKilled, CrashLoopBackOff) with optional AI summary | Initial v0.1 implementation and reference architecture in Go |
| **[Kubernetes Incident Evidence Collector](https://github.com/marcocristofolini/kubernetes-incident-evidence-collector)** | Case study on AI-assisted SRE tooling: read-only Python CLI emitting structured JSON incident snapshots with fixed resource allowlists, default event-message suppression, and atomic POSIX 0600 output | Reviewed prototype with mock-based automated tests; live-cluster validation pending |

## Platform Engineering, Reliability & Cloud reference projects

- **[Platform Engineering Reference](https://github.com/marcocristofolini/platform-engineering-reference):** Backstage, Kubernetes, Argo CD (GitOps), and OpenTelemetry reference architecture for developer self-service.
- **[Production Readiness Framework](https://github.com/marcocristofolini/production-readiness-framework):** practical 9-dimension service review covering SLOs, failure modes, overload protection, backups, deployment safety, observability, incident response, security, and FinOps.
- **[Terraform Cloud Platform](https://github.com/marcocristofolini/terraform-cloud-platform):** modular Terraform/OpenTofu infrastructure reference separating reusable modules from environment composition.
- **[Observability Stack](https://github.com/marcocristofolini/observability-stack):** local OpenTelemetry-first stack with OpenTelemetry Collector, Prometheus, Grafana Loki, Grafana Tempo, and Grafana.
- **[Kubernetes SRE Playbook](https://github.com/marcocristofolini/kubernetes-sre-playbook):** reproducible Kubernetes failure scenarios (OOMKilled, CrashLoopBackOff, ephemeral-storage eviction), runbooks, and structured troubleshooting method.
- **CLI & operational utilities:** [kubectl-aks-cert-expiration](https://github.com/marcocristofolini/kubectl-aks-cert-expiration) (Go `kubectl` plugin), [kubernetes-resource-calculator](https://github.com/marcocristofolini/kubernetes-resource-calculator) (Python), and [kind-tf](https://github.com/marcocristofolini/kind-tf) (local Kind clusters with Terraform).

*These repositories are reference implementations, prototypes, and labs; each documents its own limitations.*

## How I approach system design

- **Reliability is operational:** define what matters through SLIs/SLOs, make changes observable, and rehearse recovery before incidents.
- **A platform succeeds when teams adopt it:** keep the default path safe, documented, and easier than bespoke infrastructure.
- **Security is part of the design:** enforce isolation, least privilege, fail-closed policy-as-code, reviewable changes, and explicit operational boundaries.
- **Evidence beats confidence:** separate observed facts from hypotheses; in AI systems, models assist and explain, while deterministic validation, policies, and human approval retain authority.

**Core stack:** AWS · Azure / AKS · GCP / GKE · Kubernetes · Backstage · Terraform / OpenTofu / Bicep · Argo CD / Flux / Argo Rollouts · Azure DevOps · OPA / Rego · Python / FastAPI / Go · OpenTelemetry · Prometheus / Grafana / Loki / Tempo · Datadog · PostgreSQL / pgvector · MCP & AI Guardrails · FinOps · PCI-DSS-aware operations.

**Credentials earned:** CKA (2023) · AWS Solutions Architect - Associate (2023) · Istio Certified Associate (2022) · Terraform Associate (2022). *Current renewal/expiration status is not asserted.*

**Languages:** Portuguese (native) · English (advanced professional) · Spanish (limited working proficiency).

**Contact:** [LinkedIn](https://www.linkedin.com/in/marcocristofolini/) · [Portfolio](https://marcocristofolini.dev)
