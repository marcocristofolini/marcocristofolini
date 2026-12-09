# Marco Cristofolini

**Principal Site Reliability Engineer & Engenheiro Principal de Plataforma | Cloud, Kubernetes e IA Aplicada a Operações**

Trabalho com sistemas e práticas de engenharia que tornam a produção mais fácil de operar: **serviços confiáveis, plataformas internas compartilhadas, entregas seguras, recuperação rápida de incidentes e IA orientada a evidências para SRE e Engenharia de Plataforma**.

[LinkedIn](https://www.linkedin.com/in/marcocristofolini/) · [Portfólio](https://marcocristofolini.dev) · [Tracecroft AI (`ai-sre-rca`)](https://github.com/marcocristofolini/ai-sre-rca) · [CloudPilot AI](https://github.com/marcocristofolini/cloudpilot-ai) · [PeakGuard AI](https://github.com/marcocristofolini/peakguard-ai) · [English](README.md)

Sou **Principal SRE, Engenheiro Principal de Plataforma e ex-SRE Tech Lead**, com **mais de 13 anos** em infraestrutura, sistemas distribuídos e engenharia de plataformas. Trabalho diretamente com AWS, Azure e GCP e também na definição de direção técnica, padrões arquiteturais e capacitação de equipes que operam serviços críticos. Minha trajetória vai de hospedagem 24x7 a plataformas globais para desenvolvedores, infraestrutura de fintech regulada e sistemas de IA com validação determinística para operações e plataformas.

## Resultados e escala

| Escopo | Resultado documentado |
| --- | --- |
| **Adoção de plataforma - Ambev / AB InBev** | Plataforma interna baseada em Backstage adotada por **250+ squads**, com **800+ serviços** catalogados na América Latina e Europa |
| **Experiência do desenvolvedor - Ambev / AB InBev** | Onboarding de novos serviços reduzido de **~2 semanas para menos de 1 dia** com Golden Paths, templates reutilizáveis e autosserviço |
| **Governança técnica - Ambev / AB InBev** | **20+ RFCs/ADRs adotados** em parceria com Segurança, Arquitetura Corporativa e FinOps; operação Kubernetes multicloud (AKS, EKS e GKE) |
| **Recuperação de incidentes - Caju** | MTTR reduzido de **~120 para ~40 minutos (-67%)**; detecção de **~30 para ~2 minutos**; incidentes recorrentes **-40%**; disponibilidade crítica de **99,5% para 99,9%** |
| **Entrega de software - Caju** | Lead time de mudanças reduzido de **~2 semanas para menos de 2 dias** com GitOps e entrega progressiva |
| **Eficiência em cloud - Caju** | Custos AWS reduzidos em **~28% (~R$ 45 mil/mês)** com rightsizing, autoscaling e limpeza de recursos |
| **Modernização 24x7 - HostGator / EIG** | Migração de **~80% dos workloads de produção** para AWS e padronização/automação Linux em **1.000+ servidores** |

*Os resultados acima vêm das experiências profissionais, não dos projetos pessoais publicados no GitHub.*

## Liderança técnica na prática

### Ambev / AB InBev · Principal Site Reliability Engineer & Principal Platform Engineer (2020-2023)

- Liderei o desenvolvimento e a adoção de uma **plataforma interna para desenvolvedores (IDP) com Backstage**, Golden Paths, catálogo de serviços, documentação e templates de autosserviço, atendendo organizações de engenharia na América Latina e Europa.
- Projetei e operei capacidades de plataforma Kubernetes multicloud em **Azure AKS, AWS EKS e GCP GKE**. Padronizei Infraestrutura como Código e CI/CD com **Terraform / OpenTofu, Azure DevOps e GitOps**.
- Trabalhei com equipes de Segurança, Arquitetura Corporativa e FinOps para transformar requisitos em guardrails de plataforma e **mais de 20 RFCs/ADRs adotados**. Fiz mentoria de engenheiros e lideranças técnicas entre regiões.

### Caju Benefícios · SRE Tech Lead | Platform & Reliability Engineering (2023-2026)

- Atuei de forma transversal com **12 squads, cerca de 60 microsserviços e cinco clusters Amazon EKS** em uma fintech regulada, combinando trabalho técnico em produção e liderança.
- Estruturei **SLIs/SLOs, error budgets, observabilidade acionável, runbooks, postmortems e práticas de plantão**. O tempo de detecção caiu de **~30 para ~2 minutos** e os incidentes recorrentes diminuíram **~40%**.
- Aumentei a segurança das entregas com **Argo CD, Flux, Argo Rollouts e Flagger**, além de ampliar o autosserviço com padrões de infraestrutura baseados em Terraform e iniciativas de FinOps.
- Trabalhei com **requisitos PCI-DSS**, controles de identidade e acesso, gestão de secrets e guardrails de segurança em produção. Isso **não** significa que conduzi auditorias ou certificações PCI.

### Endurance International Group / HostGator · Senior DevOps & Infrastructure Engineer (2013-2020)

- Participei da modernização de sistemas de hospedagem de alto tráfego sob operação 24x7; liderei a migração de **~80% dos workloads de produção** de infraestrutura local para AWS.
- Automatizei o provisionamento e padronizei a infraestrutura Linux, elevando a consistência operacional de uma frota de **mais de 1.000 servidores**.

## Portfólio de projetos com IA para SRE, Plataforma e FinOps

Construo projetos abertos focados em um desafio prático da engenharia moderna: **usar IA para acelerar investigações, provisionamento de plataforma e planejamento de capacidade sem permitir que um modelo invente causas raiz, gere infraestrutura insegura ou ultrapasse fronteiras de segurança**.

### 1. [Tracecroft AI (`ai-sre-rca`)](https://github.com/marcocristofolini/ai-sre-rca) - Investigação SRE Orientada a Evidências e Remediação Controlada

**Plataforma multi-tenant de análise de causa raiz (RCA) e remediação controlada para Kubernetes e serviços distribuídos (`v0.8.0-rc.3`).**

| Decisão arquitetural | Implementação |
| --- | --- |
| **Diagnóstico determinístico multi-causa** | RCA determinística vincula causas confirmadas (`root_causes`) a evidências de Kubernetes e telemetria com integridade verificada por hashes SHA-256; telemetria ausente resulta em veredito inconclusivo com `telemetry_coverage` |
| **Conectividade híbrida outbound-only** | Agente Kubernetes somente leitura (`helm/tracecroft-agent`) abre conexão WSS de saída com **24 RPCs tipados em allowlist** - zero portas de entrada, nunca proxy HTTP cru ou shell |
| **Zero-LLM, BYOK e redação pré-LLM** | Vereditos são 100% determinísticos; Copilot/IA opcional por tenant (`disabled`, `managed` ou `byok` criptografado com Fernet) protegido por redator determinístico de segredos e PII (chaves PEM, JWTs, tokens AWS/GitHub, senhas de URI, e-mails, CPF, SSN, cartões Luhn) |
| **Remediação fisicamente isolada (four-eyes)** | Serviço FastAPI separado (`app.remediation.main:app`) e `helm/tracecroft-remediator-agent` com `ServiceAccount` próprio, `Role` restrita a `deployments/scale`, atestação HMAC four-eyes, dry-run server-side, detecção de drift e rollback |
| **Multi-tenancy e operação** | OIDC + Next.js PKCE, RBAC em banco, PostgreSQL + pgvector (Awareness Graph), SSE com replay, webhooks HMAC-SHA256 (Alertmanager, PagerDuty, Opsgenie, Datadog), Prometheus `/metrics` e Helm chart hardened |

<a href="https://github.com/marcocristofolini/ai-sre-rca/blob/main/docs/images/app-multicausal-kind-running.png"><img src="https://raw.githubusercontent.com/marcocristofolini/ai-sre-rca/main/docs/images/app-multicausal-kind-running.png" width="700" alt="Interface Tracecroft AI (ai-sre-rca) mostrando causas independentes e evidências vinculadas em incidente controlado no Kind" /></a>

*Imagem: investigação local controlada em Kind, exibida como resultado somente leitura; não é um incidente de produção. O projeto é um release candidate em desenvolvimento, sem alegação de implantação em produção.*

[Arquitetura e fronteiras de segurança](https://github.com/marcocristofolini/ai-sre-rca#architectural--security-boundaries) · [Capturas da aplicação](https://github.com/marcocristofolini/ai-sre-rca#application-screenshots--running-local-demo) · [Validação e quality gates](https://github.com/marcocristofolini/ai-sre-rca#validation--quality-gates)

### 2. [CloudPilot AI (`cloudpilot-ai`)](https://github.com/marcocristofolini/cloudpilot-ai) - Internal Developer Platform Assistida por IA

**IDP que transforma pedidos em linguagem natural (PT-BR e EN) em infraestrutura padronizada a partir de catálogo aprovado, com validação determinística de Terraform, políticas OPA/Rego fail-closed, guardrails FinOps, aprovação humana e servidor MCP.**

| Capacidade | Implementação |
| --- | --- |
| **Catálogo aprovado e Terraform determinístico** | Linguagem natural mapeada para módulos tipados (`extra="forbid"`, S3 e SQS+DLQ) com validação real `terraform fmt/init/validate` em CI; controles de segurança nunca são definidos pelo modelo |
| **Policy-as-Code fail-closed** | Políticas OPA/Rego testadas unitariamente e executadas via `opa eval` e Conftest como única autoridade de autorização |
| **Terraform PR Reviewer e FinOps** | Analisa plan JSON destacando recursos afetados, mudanças críticas/IAM e risco; estimativas FinOps onde preço ausente é `unpriced` (nunca `0`) e budget guardrails |
| **AI Gateway, aprovação humana e MCP** | Gateway com allowlist, rate limit, redação, filtro de prompt injection e auditoria; máquina de estados com compare-and-set atômico e aprovação por outro membro do time; **servidor MCP com 10 ferramentas** |
| **Portal e observabilidade** | Portal React bilíngue (PT-BR/EN), FastAPI + PostgreSQL, logs JSON com correlation id, Prometheus, OpenTelemetry e Grafana |

<a href="https://github.com/marcocristofolini/cloudpilot-ai/blob/main/docs/media/screenshots/pt-BR-overview.png"><img src="https://raw.githubusercontent.com/marcocristofolini/cloudpilot-ai/main/docs/media/screenshots/pt-BR-overview.png" width="700" alt="Portal CloudPilot AI em português exibindo visão geral de solicitações, políticas e aprovações" /></a>

*Escopo: MVP/portfólio validado localmente e em CI; nenhum recurso AWS real é provisionado (sem `terraform apply`), preços FinOps são demonstrativos e integrações Bedrock/GitHub App são testadas via stubs/mocks.*

### 3. [PeakGuard AI (`peakguard-ai`)](https://github.com/marcocristofolini/peakguard-ai) - Simulador de Capacidade, SLO e FinOps com IA Explicável

**Demonstrador reproduzível de capacidade, confiabilidade e FinOps que compara autoscaling reativo versus antecipativo sob a mesma carga, expondo risco de SLO e custo estimado - incluindo cenários em que antecipar custa mais.**

- **Simulações auditáveis e reproduzíveis:** API FastAPI + dashboard Next.js com seeds fixas (Pico Previsível, Pico Inesperado e Previsão Incorreta), sem métricas embutidas no frontend.
- **IA sob validação determinística:** seleção assistida por LLM sempre sujeita a validador determinístico de regras de segurança; quando nenhuma política é segura, o sistema apresenta **abstenção explícita**.
- **Qualidade e verificação:** CI em GitHub Actions (Python, frontend e CodeQL), arquitetura interativa (Archify) e ensaios locais observados em Kind.

<a href="https://github.com/marcocristofolini/peakguard-ai/blob/main/docs/p7-dashboard.png"><img src="https://raw.githubusercontent.com/marcocristofolini/peakguard-ai/main/docs/p7-dashboard.png" width="700" alt="Dashboard PeakGuard AI comparando autoscaling reativo e antecipativo sob SLO e custo" /></a>

*Escopo: projeto pessoal com demanda sintética e custos estimados, acompanhado de métricas observadas em ensaio local em Kind (sem alegação de economia em produção).*

### Outros projetos de IA e Engenharia de Incidentes

| Projeto | Foco técnico | Estágio / Escopo |
| --- | --- | --- |
| **[AI SRE (`ai-sre`)](https://github.com/marcocristofolini/ai-sre)** | RCA 100% somente leitura para Kubernetes (Apache-2.0): webhooks do Alertmanager, ramo preditivo com Isolation Forest, ferramentas read-only (Kubernetes, Prometheus, Loki, GitHub, runbooks), memória em PostgreSQL + pgvector, aprovação humana (dashboard/Slack) e Helm chart | Validado em CI e cluster Kind com cenários sintéticos; sem validação em cluster de produção |
| **[Kubernetes RCA Engine](https://github.com/marcocristofolini/kubernetes-rca-engine)** | Motor determinístico em Go ("evidência primeiro, inferência depois") que separa sintomas de causas raiz (eviction por ephemeral-storage, OOMKilled, CrashLoopBackOff) com resumo opcional por IA | Implementação inicial v0.1 e arquitetura de referência em Go |
| **[Kubernetes Incident Evidence Collector](https://github.com/marcocristofolini/kubernetes-incident-evidence-collector)** | Estudo de caso de desenvolvimento assistido por IA para SRE: CLI Python somente leitura com snapshot JSON estruturado, allowlist fixa, supressão de mensagens sensíveis por padrão e escrita atômica POSIX 0600 | Protótipo revisado com testes automatizados via mocks; validação em cluster real pendente |

## Projetos de referência em Plataforma, Confiabilidade e Cloud

- **[Platform Engineering Reference](https://github.com/marcocristofolini/platform-engineering-reference):** arquitetura de referência de IDP com Backstage, Kubernetes, Argo CD (GitOps) e workloads observáveis por padrão com OpenTelemetry.
- **[Production Readiness Framework](https://github.com/marcocristofolini/production-readiness-framework):** revisão prática de prontidão para produção em 9 dimensões (SLOs, modos de falha, capacidade/sobrecarga, backup, deploy/rollback, observabilidade, incidentes, segurança e FinOps).
- **[Terraform Cloud Platform](https://github.com/marcocristofolini/terraform-cloud-platform):** exemplos modulares de infraestrutura Terraform/OpenTofu separando módulos reutilizáveis e composição por ambiente.
- **[Observability Stack](https://github.com/marcocristofolini/observability-stack):** stack local OpenTelemetry-first com OpenTelemetry Collector, Prometheus, Grafana Loki, Grafana Tempo e Grafana.
- **[Kubernetes SRE Playbook](https://github.com/marcocristofolini/kubernetes-sre-playbook):** cenários reproduzíveis de falha em Kubernetes (OOMKilled, CrashLoopBackOff, ephemeral-storage eviction), runbooks e método estruturado de troubleshooting.
- **Utilitários CLI e automação:** [kubectl-aks-cert-expiration](https://github.com/marcocristofolini/kubectl-aks-cert-expiration) (plugin `kubectl` em Go), [kubernetes-resource-calculator](https://github.com/marcocristofolini/kubernetes-resource-calculator) (Python) e [kind-tf](https://github.com/marcocristofolini/kind-tf) (Kind com Terraform).

*São implementações de referência, protótipos e laboratórios; cada repositório documenta suas limitações.*

## Como abordo o desenho de sistemas

- **Confiabilidade é prática operacional:** definir SLIs/SLOs, observar mudanças e ensaiar recuperação antes dos incidentes.
- **Plataformas precisam ser adotadas:** tornar o caminho padrão mais seguro, documentado e simples do que construir infraestrutura isolada.
- **Segurança começa no desenho:** isolamento, privilégio mínimo, policy-as-code fail-closed, alterações revisáveis e limites explícitos de operação.
- **Evidência antes de convicção:** separar fatos de hipóteses; em sistemas com IA, o modelo auxilia e explica, mas validação determinística, políticas e aprovação humana mantêm a autoridade.

**Tecnologias principais:** AWS · Azure / AKS · GCP / GKE · Kubernetes · Backstage · Terraform / OpenTofu / Bicep · Argo CD / Flux / Argo Rollouts · Azure DevOps · OPA / Rego · Python / FastAPI / Go · OpenTelemetry · Prometheus / Grafana / Loki / Tempo · Datadog · PostgreSQL / pgvector · MCP & Guardrails de IA · FinOps · operação sob requisitos PCI-DSS.

**Certificações obtidas:** CKA (2023) · AWS Solutions Architect - Associate (2023) · Istio Certified Associate (2022) · Terraform Associate (2022). *Não afirmo validade ou renovação atual.*

**Idiomas:** Português (nativo) · Inglês (avançado profissional) · Espanhol (proficiência profissional limitada).

**Contato:** [LinkedIn](https://www.linkedin.com/in/marcocristofolini/) · [Portfólio](https://marcocristofolini.dev)
