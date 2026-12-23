<div align="center">
  <img src="assets/header-banner.svg" alt="Jhosefh Teles — Analytics Engineer & Business Intelligence Analyst" width="100%" />

  <p align="center">
    <a href="#-about-me-en"><strong>🇺🇸 English</strong></a> • 
    <a href="#-sobre-mim-pt-br"><strong>🇧🇷 Português</strong></a>
  </p>

  <p align="center">
    <a href="https://www.linkedin.com/in/jhosefh-teles/">
      <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
    </a>
    <a href="mailto:jhosefhtelles@gmail.com">
      <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
    </a>
    <img src="https://img.shields.io/badge/Location-Manaus,_Brazil-0f172a?style=for-the-badge&logo=google-maps&logoColor=00d2ff" alt="Location" />
  </p>
</div>

---

## 🇺🇸 About Me (EN)

I am an **Analytics Engineer and Business Intelligence Analyst** focused on turning operational, commercial, and financial data into reliable tables, automated ELT pipelines, and clear management reports.

- **Career Progression:** I started in Nov 2020 as an apprentice in operational control and service scheduling at **AEGEA Saneamento**, transitioned to full-time CLT in Jan 2023, earned internal promotions into commercial and multi-unit financial Data & BI roles (supporting Águas de Manaus, Águas do Pará, Águas do Rio, and AEGEA Holding) in 2024–2025, and joined **Indicium AI** as an Analytics Engineer in Apr 2026.
- **Core Stack:** `SQL` • `dbt` • `Databricks` • `Snowflake` • `BigQuery` • `Python` • `PySpark` • `Power BI (DAX, Power Query)` • `Power Automate` • `Git`
- **Practical Impact:**
  - **Analytics Engineering (`Indicium AI`):** Develop, test, and document modular ELT models (`Staging` ➔ `Intermediate` ➔ `Star Schema Marts`) in `dbt`, `Snowflake`, and `Databricks`. Standardized dbt model templates, schema tests, and AI-assisted coding workflows to cut new pipeline delivery cycles from ~2 weeks to 3 days per sprint (~78% reduction) and reduced heavy SQL runtime execution by ~45%.
  - **Financial & Commercial BI (`AEGEA Saneamento`):** Supported planning and finance teams across multiple group units (Águas de Manaus, Águas do Pará, Águas do Rio, and AEGEA Holding), automating budget vs. actuals tracking (`CAPEX` and `OPEX`) in `Databricks` and `Power BI`, cutting monthly closing report preparation time by ~40%, building `SQL` delinquency aging queries that helped commercial and field teams increase monthly recovered revenue by 8%, and saving ~20 hours/week of manual spreadsheet entry via `Power Automate` and `PowerApps`.

### 📌 Featured Flagship Case Studies (Top 6)

- **[`dbt-dataops-governance-engine`](https://github.com/jhsfhtls/dbt-dataops-governance-engine)** — *AI-Accelerated Analytics Engineering & Static SQL/dbt Governance (`Python`, `dbt`, `DuckDB`, `Snowflake`, `Databricks`, `sqlglot`, `FastAPI`, `MCP`)*  
  Zero-execution `sqlglot` AST auditor for SQL and dbt Jinja models, multi-cloud dialect transpiler, automated Medallion scaffolder (`ODCS v3.1` contracts), and Slim CI (`state:modified+`) across SDK, CLI, FastAPI, and MCP.
- **[`finops-capex-revenue-lakehouse`](https://github.com/jhsfhtls/finops-capex-revenue-lakehouse)** — *Financial Planning (CAPEX/OPEX), Delinquency Aging & Cloud FinOps Lakehouse (`Python`, `DuckDB`, `dbt`, `Parquet`, `Power BI`, `FastAPI`, `MCP`)*  
  Deterministic Medallion lakehouse (`seed=42`, zero PII) enforcing `DECIMAL` monetary precision, `ODCS v3.1` double-entry contracts, Kimball Star Schema marts in `dbt-duckdb`, Power BI DAX models, and 4-interface parity.
- **[`semantic-bi-nl2sql-gateway`](https://github.com/jhsfhtls/semantic-bi-nl2sql-gateway)** — *dbt Semantic-Layer Compiler, Power BI Codegen & AST-Guarded NL2SQL (`Python`, `dbt`, `DuckDB`, `sqlglot`, `Power BI`, `FastAPI`, `MCP`)*  
  Deterministic semantic compiler over dbt models generating Power BI `DAX`/`TMDL` measures, `Power Query M` scripts, WCAG 2.1 AA themes, and AST-firewalled read-only DuckDB analytical queries.
- **[`streaming-iceberg-spark-wap-rescue-kit`](https://github.com/jhsfhtls/streaming-iceberg-spark-wap-rescue-kit)** — *Out-of-Order CDC Streaming, Iceberg v2 WAP & Spark Cluster Rescue (`Python`, `PySpark`, `Apache Iceberg`, `Redpanda`, `FastAPI`, `MCP`)*  
  Watermarked CDC ingestion with atomic Write-Audit-Publish (`WAP`) branching, `< 1s` time-travel rollback, `>= 10x` small-file compaction & skew salting benchmarks, and strict `DECIMAL(18,4)` accounting.
- **[`enterprise-agent-eval-runtime`](https://github.com/jhsfhtls/enterprise-agent-eval-runtime)** — *Pre-Retrieval ACL Hybrid RAG, ACI Tool Firewall & Statistical A/B Evals (`Python`, `SQLite WAL`, `OpenTelemetry`, `FastAPI`, `MCP`)*  
  Enforces tenant/role ACL filtering inside BM25 + vector retrieval (`0.0%` cross-role leakage), `SQLite WAL` HITL approval checkpoints, Pointer-over-Copy memory, `45`-scenario Paired Bootstrap A/B evals (`USD 0.00`), and `gen_ai.*` OTel telemetry.
- **[`shadow-cutover-parity-verifier`](https://github.com/jhsfhtls/shadow-cutover-parity-verifier)** — *Zero-Downtime Strangler Fig Cutover & Streaming Parity Verifier (`Python`, `DuckDB`, `SQLite WAL`, `FastAPI`, `MCP`)*  
  Proves mathematical `DECIMAL(18,4)` (`100k+` rows `< 5s`) and REST contract parity before traffic cutover via `SideEffectGuard` barriers, 6-category root-cause diagnostics, and `< 50ms` `SHA-256` canary rollback.

<details>
<summary><strong>📂 Full Open-Core Portfolio Catalog — All 18 Repositories by Domain</strong></summary>

#### 1. Analytics Engineering, dbt & Semantic BI (4)
| Repository | Core Focus | Stack |
| :--- | :--- | :--- |
| [`dbt-dataops-governance-engine`](https://github.com/jhsfhtls/dbt-dataops-governance-engine) | Static SQL/dbt AST auditor, dialect transpiler, Medallion scaffolder & Slim CI | `Python`, `dbt`, `DuckDB`, `Snowflake`, `Databricks`, `sqlglot`, `MCP` |
| [`semantic-bi-nl2sql-gateway`](https://github.com/jhsfhtls/semantic-bi-nl2sql-gateway) | dbt semantic-layer compiler, Power BI DAX/TMDL/M codegen & AST NL2SQL | `Python`, `dbt`, `DuckDB`, `sqlglot`, `Power BI`, `FastAPI`, `MCP` |
| [`finops-capex-revenue-lakehouse`](https://github.com/jhsfhtls/finops-capex-revenue-lakehouse) | CAPEX/OPEX budget tracking, receivables aging & Cloud/AI FinOps lakehouse | `Python`, `DuckDB`, `dbt`, `Parquet`, `Power BI`, `FastAPI`, `MCP` |
| [`adventureworks-analytics`](https://github.com/jhsfhtls/adventureworks-analytics) | Kimball Star Schema dimensional modeling across 60+ raw ERP tables | `dbt Core`, `SQL`, `Databricks`, `Power BI` |

#### 2. Data Engineering, Lakehouse, Streaming & Migrations (5)
| Repository | Core Focus | Stack |
| :--- | :--- | :--- |
| [`streaming-iceberg-spark-wap-rescue-kit`](https://github.com/jhsfhtls/streaming-iceberg-spark-wap-rescue-kit) | Out-of-order CDC streaming, Iceberg v2 WAP branching & Spark cluster rescue | `Python`, `PySpark`, `Apache Iceberg`, `Redpanda`, `FastAPI`, `MCP` |
| [`shadow-cutover-parity-verifier`](https://github.com/jhsfhtls/shadow-cutover-parity-verifier) | Strangler Fig dual-run shadow diffing, root-cause classifier & canary rollback | `Python`, `DuckDB`, `SQLite WAL`, `FastAPI`, `MCP` |
| [`legacy-connector-entity-resolution-kit`](https://github.com/jhsfhtls/legacy-connector-entity-resolution-kit) | Hostile legacy ingestion (`cp1252`, `429/401`), drift quarantine & reversible MDM | `Python`, `SQLite WAL`, `ODCS v3.1`, `FastAPI`, `MCP` |
| [`ops-sla-telemetry-lakehouse`](https://github.com/jhsfhtls/ops-sla-telemetry-lakehouse) | Event-driven field SLA telemetry (`99%` SLO burn rate, `MTTR`/`MTBF`) | `Python`, `DuckDB`, `dbt`, `Parquet`, `SQLite WAL`, `MCP` |
| [`public-data-gateway`](https://github.com/jhsfhtls/public-data-gateway) | Modular Medallion lakehouse & `ODCS v3.1` contracts for public datasets | `Python`, `DuckDB`, `dbt`, `Parquet`, `FastAPI`, `MCP` |

#### 3. Forward Deployed Platforms, Transactional Systems & Edge Analytics (4)
| Repository | Core Focus | Stack |
| :--- | :--- | :--- |
| [`fde-ops-workbench-platform`](https://github.com/jhsfhtls/fde-ops-workbench-platform) | Multi-tenant ops workbench (`PostgreSQL 16 FORCE RLS`, Four-Eyes outbox, `Next.js 15`, IaC) | `Python`, `PostgreSQL`, `Redis`, `Next.js`, `Terraform`, `Helm`, `OTel` |
| [`transactional-webhook-ledger-gateway`](https://github.com/jhsfhtls/transactional-webhook-ledger-gateway) | Raw-bytes `HMAC-SHA256` webhooks, immutable `DECIMAL(18,4)` ledger & D+1 reconciliation | `Python`, `SQLite WAL`, `HMAC`, `FastAPI`, `MCP` |
| [`zfm-industrial-oee-iot-lakehouse`](https://github.com/jhsfhtls/zfm-industrial-oee-iot-lakehouse) | Purdue/ISA-95 DMZ OT/IT telemetry, `ISO 22400` OEE & Suframa PIN/PPB compliance | `Python`, `DuckDB`, `dbt`, `Parquet`, `FastAPI`, `MCP` |
| [`core-b2b-showcase-portal`](https://github.com/jhsfhtls/core-b2b-showcase-portal) | Offline-first PWA analytics portal with dual `DuckDB-Wasm` + FastAPI execution | `Next.js`, `TypeScript`, `DuckDB-Wasm`, `Python`, `Cloudflare Pages` |

#### 4. Applied AI, ML Feature Platforms & AI Governance (5)
| Repository | Core Focus | Stack |
| :--- | :--- | :--- |
| [`enterprise-agent-eval-runtime`](https://github.com/jhsfhtls/enterprise-agent-eval-runtime) | Pre-retrieval ACL Hybrid RAG, ACI tool firewall, HITL & Paired-Bootstrap evals | `Python`, `SQLite WAL`, `OpenTelemetry`, `FastAPI`, `MCP` |
| [`realtime-feature-drift-decision-engine`](https://github.com/jhsfhtls/realtime-feature-drift-decision-engine) | Zero-leakage `DuckDB ASOF` / `Redis` feature parity, sub-15ms SHAP & `PSI`/`KS` breaker | `Python`, `DuckDB`, `Redis`, `SHAP`, `FastAPI`, `MCP` |
| [`privacy-cleanroom-ai-redteam-kit`](https://github.com/jhsfhtls/privacy-cleanroom-ai-redteam-kit) | PSI Data Clean Rooms, bounded Differential Privacy, SHAP fairness & OWASP LLM probes | `Python`, `DuckDB`, `sqlglot`, `scikit-learn`, `SHAP`, `MCP` |
| [`multimodal-doc-fiscal-hitl-engine`](https://github.com/jhsfhtls/multimodal-doc-fiscal-hitl-engine) | Zero-hallucination OCR/fiscal audit (`EXIF` shield, Mod-11 NF-e) & `SHA-256` HITL queue | `Python`, `OCR`, `SQLite WAL`, `FastAPI`, `MCP` |
| [`passive-eng-blackbox-explainer`](https://github.com/jhsfhtls/passive-eng-blackbox-explainer) | Read-only Git/AST hotspot & legacy miner with physically verified citations | `Python`, `DuckDB`, `AST`, `FastAPI`, `MCP` |

</details>

---

## 🇧🇷 Sobre Mim (PT-BR)

Sou **Engenheiro de Analytics e Analista de Business Intelligence**, focado em transformar dados operacionais, comerciais e financeiros em modelos dimensionais confiáveis, rotinas ELT automatizadas e painéis gerenciais claros.

- **Trajetória:** Iniciei em nov/2020 como Jovem Aprendiz no controle operacional e programação de serviços na **AEGEA Saneamento**, fui efetivado CLT em jan/2023, conquistei promoções internas para atuação comercial e financeira multi-unidade com Dados & BI (apoiando Águas de Manaus, Águas do Pará, Águas do Rio e Holding AEGEA) em 2024–2025 e entrei na **Indicium AI** como Engenheiro de Analytics em abr/2026.
- **Stack Principal:** `SQL` • `dbt` • `Databricks` • `Snowflake` • `BigQuery` • `Python` • `PySpark` • `Power BI (DAX, Power Query)` • `Power Automate` • `Git`
- **Entregas Práticas:**
  - **Analytics Engineering (`Indicium AI`):** Desenvolvimento, testes e documentação de modelos ELT modulares (`Staging` ➔ `Intermediate` ➔ `Marts em Star Schema`) em `dbt`, `Snowflake` e `Databricks`. Padronizei templates no dbt, testes de schema e fluxos de código assistidos por IA, reduzindo o tempo de desenvolvimento/refatoração de ~2 semanas para 3 dias por demanda (~78%) e o tempo de execução de queries pesadas em ~45%.
  - **BI Financeiro, Comercial & Automação (`AEGEA Saneamento`):** Apoiei as áreas de planejamento e finanças de múltiplas unidades do grupo (Águas de Manaus, Águas do Pará, Águas do Rio e Holding AEGEA), automatizando o acompanhamento de orçado vs. realizado (`CAPEX` e `OPEX`) no `Databricks` e `Power BI`, reduzindo em ~40% o tempo de preparação do fechamento mensal, criando consultas de *aging* de inadimplência em `SQL` que apoiaram as equipes comercial e de campo a elevar em 8% a receita mensal recuperada, e economizando ~20 horas semanais de trabalho manual com fluxos no `Power Automate` e `PowerApps`.

### 📌 Estudos de Caso em Destaque (Top 6)

- **[`dbt-dataops-governance-engine`](https://github.com/jhsfhtls/dbt-dataops-governance-engine)** — *Analytics Engineering Acelerada por IA & Governança Estática SQL/dbt (`Python`, `dbt`, `DuckDB`, `Snowflake`, `Databricks`, `sqlglot`, `FastAPI`, `MCP`)*  
  Auditor estático AST via `sqlglot` sem execução de queries para SQL e modelos dbt/Jinja, transpilador multi-cloud, scaffolder Medallion (`ODCS v3.1`) e Slim CI (`state:modified+`) via SDK, CLI, FastAPI e MCP.
- **[`finops-capex-revenue-lakehouse`](https://github.com/jhsfhtls/finops-capex-revenue-lakehouse)** — *Lakehouse de Planejamento Financeiro (CAPEX/OPEX), Inadimplência & FinOps (`Python`, `DuckDB`, `dbt`, `Parquet`, `Power BI`, `FastAPI`, `MCP`)*  
  Lakehouse Medallion determinístico (`seed=42`, zero PII) com precisão monetária em `DECIMAL`, contratos `ODCS v3.1` de partidas dobradas, Star Schema em `dbt-duckdb`, modelos Power BI DAX e paridade nas 4 interfaces.
- **[`semantic-bi-nl2sql-gateway`](https://github.com/jhsfhtls/semantic-bi-nl2sql-gateway)** — *Compilador de Camada Semântica dbt, Codegen Power BI & Gateway NL2SQL (`Python`, `dbt`, `DuckDB`, `sqlglot`, `Power BI`, `FastAPI`, `MCP`)*  
  Compilador semântico determinístico sobre modelos dbt que gera medidas `DAX`/`TMDL`, scripts `Power Query M`, tema WCAG 2.1 AA para Power BI e queries NL2SQL protegidas por firewall AST em DuckDB *read-only*.
- **[`streaming-iceberg-spark-wap-rescue-kit`](https://github.com/jhsfhtls/streaming-iceberg-spark-wap-rescue-kit)** — *Streaming CDC Out-of-Order, Iceberg v2 WAP & Cluster Rescue (`Python`, `PySpark`, `Apache Iceberg`, `Redpanda`, `FastAPI`, `MCP`)*  
  Ingestão CDC com watermark, Write-Audit-Publish (`WAP`) atômico por branch, rollback `< 1s` via time-travel, benchmarks de compactação `>= 10x` / skew salting e invariantes financeiros em `DECIMAL(18,4)`.
- **[`enterprise-agent-eval-runtime`](https://github.com/jhsfhtls/enterprise-agent-eval-runtime)** — *RAG Híbrido com ACL Pré-Recuperação, Firewall ACI & Evals A/B Estatísticos (`Python`, `SQLite WAL`, `OpenTelemetry`, `FastAPI`, `MCP`)*  
  Filtra tenant e roles no BM25 + vetor antes do scoring (`0.0%` de vazamento), impõe checkpoints HITL em `SQLite WAL`, compactação *Pointer-over-Copy*, `45` cenários Paired Bootstrap (`USD 0.00`) e telemetria OTel `gen_ai.*`.
- **[`shadow-cutover-parity-verifier`](https://github.com/jhsfhtls/shadow-cutover-parity-verifier)** — *Verificador de Paridade Strangler Fig & Cutover Zero-Downtime (`Python`, `DuckDB`, `SQLite WAL`, `FastAPI`, `MCP`)*  
  Comprova paridade matemática em `DECIMAL(18,4)` (`100k+` linhas `< 5s`) e contratos REST antes da virada de tráfego com barreiras `SideEffectGuard`, diagnóstico em 6 causas-raiz e rollback canário `SHA-256` em `< 50ms`.

<details>
<summary><strong>📂 Catálogo Completo Open-Core — Todos os 18 Repositórios por Categoria</strong></summary>

#### 1. Analytics Engineering, dbt & Semantic BI (4)
| Repositório | Foco Principal | Stack |
| :--- | :--- | :--- |
| [`dbt-dataops-governance-engine`](https://github.com/jhsfhtls/dbt-dataops-governance-engine) | Auditor estático AST SQL/dbt, transpilador multi-cloud, scaffolder Medallion & Slim CI | `Python`, `dbt`, `DuckDB`, `Snowflake`, `Databricks`, `sqlglot`, `MCP` |
| [`semantic-bi-nl2sql-gateway`](https://github.com/jhsfhtls/semantic-bi-nl2sql-gateway) | Compilador semântico dbt, codegen Power BI (DAX/TMDL/M) & firewall AST NL2SQL | `Python`, `dbt`, `DuckDB`, `sqlglot`, `Power BI`, `FastAPI`, `MCP` |
| [`finops-capex-revenue-lakehouse`](https://github.com/jhsfhtls/finops-capex-revenue-lakehouse) | Planejamento CAPEX/OPEX, aging de inadimplência & FinOps de Nuvem/IA | `Python`, `DuckDB`, `dbt`, `Parquet`, `Power BI`, `FastAPI`, `MCP` |
| [`adventureworks-analytics`](https://github.com/jhsfhtls/adventureworks-analytics) | Modelagem dimensional Kimball Star Schema sobre 60+ tabelas brutas de ERP | `dbt Core`, `SQL`, `Databricks`, `Power BI` |

#### 2. Engenharia de Dados, Lakehouse, Streaming & Migrações (5)
| Repositório | Foco Principal | Stack |
| :--- | :--- | :--- |
| [`streaming-iceberg-spark-wap-rescue-kit`](https://github.com/jhsfhtls/streaming-iceberg-spark-wap-rescue-kit) | Streaming CDC fora de ordem, branching WAP no Iceberg v2 & resgate de clusters Spark | `Python`, `PySpark`, `Apache Iceberg`, `Redpanda`, `FastAPI`, `MCP` |
| [`shadow-cutover-parity-verifier`](https://github.com/jhsfhtls/shadow-cutover-parity-verifier) | Shadow diffing DuckDB, replay REST sem mutação, 6 causas-raiz & rollback canário | `Python`, `DuckDB`, `SQLite WAL`, `FastAPI`, `MCP` |
| [`legacy-connector-entity-resolution-kit`](https://github.com/jhsfhtls/legacy-connector-entity-resolution-kit) | Ingestão legada hostil (`cp1252`, `429/401`), quarentena ODCS v3.1 & MDM reversível | `Python`, `SQLite WAL`, `ODCS v3.1`, `FastAPI`, `MCP` |
| [`ops-sla-telemetry-lakehouse`](https://github.com/jhsfhtls/ops-sla-telemetry-lakehouse) | Lakehouse event-driven de campo & telemetria de SLA (`99%` SLO, `MTTR`/`MTBF`) | `Python`, `DuckDB`, `dbt`, `Parquet`, `SQLite WAL`, `MCP` |
| [`public-data-gateway`](https://github.com/jhsfhtls/public-data-gateway) | Lakehouse Medallion & contratos `ODCS v3.1` unificando bases públicas brasileiras/globais | `Python`, `DuckDB`, `dbt`, `Parquet`, `FastAPI`, `MCP` |

#### 3. Plataformas FDE, Sistemas Transacionais & Analytics em Borda (4)
| Repositório | Foco Principal | Stack |
| :--- | :--- | :--- |
| [`fde-ops-workbench-platform`](https://github.com/jhsfhtls/fde-ops-workbench-platform) | Workbench multi-tenant (`PostgreSQL 16 FORCE RLS`, Four-Eyes outbox, `Next.js 15`, IaC) | `Python`, `PostgreSQL`, `Redis`, `Next.js`, `Terraform`, `Helm`, `OTel` |
| [`transactional-webhook-ledger-gateway`](https://github.com/jhsfhtls/transactional-webhook-ledger-gateway) | Webhooks `HMAC-SHA256` em bytes brutos, ledger imutável `DECIMAL(18,4)` & conciliação D+1 | `Python`, `SQLite WAL`, `HMAC`, `FastAPI`, `MCP` |
| [`zfm-industrial-oee-iot-lakehouse`](https://github.com/jhsfhtls/zfm-industrial-oee-iot-lakehouse) | Telemetria industrial Purdue/ISA-95, OEE `ISO 22400` & compliance Suframa PIN/PPB | `Python`, `DuckDB`, `dbt`, `Parquet`, `FastAPI`, `MCP` |
| [`core-b2b-showcase-portal`](https://github.com/jhsfhtls/core-b2b-showcase-portal) | Portal B2B offline-first com sandbox dual `DuckDB-Wasm` + FastAPI & WCAG 2.2 AA | `Next.js`, `TypeScript`, `DuckDB-Wasm`, `Python`, `Cloudflare Pages` |

#### 4. IA Aplicada, Feature Platforms de ML & Governança de IA (5)
| Repositório | Foco Principal | Stack |
| :--- | :--- | :--- |
| [`enterprise-agent-eval-runtime`](https://github.com/jhsfhtls/enterprise-agent-eval-runtime) | RAG híbrido com ACL pré-recuperação, firewall ACI HITL & evals A/B Paired Bootstrap | `Python`, `SQLite WAL`, `OpenTelemetry`, `FastAPI`, `MCP` |
| [`realtime-feature-drift-decision-engine`](https://github.com/jhsfhtls/realtime-feature-drift-decision-engine) | Paridade `DuckDB ASOF` / `Redis` zero-leakage, SHAP `< 15ms` & circuit breaker `PSI`/`KS` | `Python`, `DuckDB`, `Redis`, `SHAP`, `FastAPI`, `MCP` |
| [`privacy-cleanroom-ai-redteam-kit`](https://github.com/jhsfhtls/privacy-cleanroom-ai-redteam-kit) | Data Clean Rooms PSI, Privacidade Diferencial, auditoria SHAP & red teaming OWASP LLM | `Python`, `DuckDB`, `sqlglot`, `scikit-learn`, `SHAP`, `MCP` |
| [`multimodal-doc-fiscal-hitl-engine`](https://github.com/jhsfhtls/multimodal-doc-fiscal-hitl-engine) | Auditoria multimodal/fiscal (`EXIF` shield, Mod-11 NF-e) & fila HITL `SHA-256` | `Python`, `OCR`, `SQLite WAL`, `FastAPI`, `MCP` |
| [`passive-eng-blackbox-explainer`](https://github.com/jhsfhtls/passive-eng-blackbox-explainer) | Minerador Git/AST de hotspots e risco legado com citações fisicamente verificadas | `Python`, `DuckDB`, `AST`, `FastAPI`, `MCP` |

</details>
