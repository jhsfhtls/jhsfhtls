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

- **Career Progression:** I started in 2020 in operational control and service scheduling at **AEGEA Saneamento**, where building Excel and Power BI tracking tools to solve daily field bottlenecks led to **two internal promotions** into the dedicated Data & BI team (`Junior Analyst` in 2024, `Mid-level Analyst` in 2025), and subsequently to international Analytics Engineering consulting at **Indicium AI** in 2026.
- **Core Stack:** `SQL` • `dbt` • `Databricks` • `Snowflake` • `BigQuery` • `Python` • `PySpark` • `Power BI (DAX, Power Query)` • `Power Automate` • `Git`
- **Practical Impact:**
  - **Analytics Engineering (`Indicium AI`):** Develop, test, and document modular ELT models (`Staging` ➔ `Intermediate` ➔ `Star Schema Marts`) in `dbt`, `Snowflake`, and `Databricks`. Standardized dbt model templates, schema tests, and AI-assisted coding workflows to cut new pipeline delivery cycles from ~2 weeks to 3 days per sprint (~78% reduction) and reduced heavy SQL runtime execution by ~45%.
  - **Financial & Commercial BI (`AEGEA Saneamento`):** Automated budget vs. actuals tracking (`CAPEX` and `OPEX`) in `Databricks` and `Power BI` for planning and finance managers, cut monthly closing report preparation time by ~40%, built `SQL` delinquency aging queries that helped commercial and field teams increase monthly recovered revenue by 8%, and saved ~20 hours/week of manual spreadsheet entry via `Power Automate` and `PowerApps`.

### 📌 Featured Case Studies
- **[`multimodal-doc-fiscal-hitl-engine`](https://github.com/jhsfhtls/multimodal-doc-fiscal-hitl-engine)** — *Multimodal Document & Fiscal Audit Engine with Zero-Hallucination & HITL Queue (`Python`, `OCR`, `SQLite WAL`, `FastAPI`, `MCP`)*  
  Stateless 2-stage document pipeline enforcing in-memory EXIF/GPS stripping, strict `DECIMAL(18,4)` Modulo-11 NF-e and ZFM PIN validation, explicit `None` uncertainty markers with evidence spans, and a `SHA-256` hash-chained `SQLite WAL` HITL queue via SDK, CLI, FastAPI, and MCP.
- **[`passive-eng-blackbox-explainer`](https://github.com/jhsfhtls/passive-eng-blackbox-explainer)** — *Passive Git/AST Engineering Intelligence & Physically Verified Code Explainer (`Python`, `DuckDB`, `AST`, `FastAPI`, `MCP`)*  
  Read-only engineering miner transforming Git history, ADRs, and logs into DuckDB hotspot/SPOF/legacy risk analytics with deterministic explanations verified against real file and commit citations (`0%` phantom citations) via SDK, CLI, FastAPI, and MCP.
- **[`transactional-webhook-ledger-gateway`](https://github.com/jhsfhtls/transactional-webhook-ledger-gateway)** — *Transactional Webhook Gateway, Immutable Double-Entry Ledger & D+1 Reconciliation (`Python`, `SQLite WAL`, `HMAC`, `FastAPI`, `MCP`)*  
  Raw-bytes `HMAC-SHA256` anti-replay webhook gateway backed by an immutable `DECIMAL(18,4)` double-entry ledger (`SQLite` triggers + `SHA-256` chain), out-of-order payment FSM, atomic transactional outbox/DLQ, multi-timezone (`Manaus`/`SP`/`UTC`) reconciliation, and chaos-tested concurrency.
- **[`core-b2b-showcase-portal`](https://github.com/jhsfhtls/core-b2b-showcase-portal)** — *Offline-First B2B Analytics Portal & Dual DuckDB-Wasm Sandbox (`Next.js`, `TypeScript`, `DuckDB-Wasm`, `Python`, `Cloudflare Pages`)*  
  Stateless PWA web portal pairing a static edge analytical sandbox (isolated DuckDB-Wasm Web Worker with `SELECT`/`WITH` guards, `LIMIT 500`, `SHA-256` verification, and execution watchdog) with optional local FastAPI engine parity, self-hosted fonts, deny-by-default LGPD consent, and WCAG 2.2 AA accessibility.
- **[`zfm-industrial-oee-iot-lakehouse`](https://github.com/jhsfhtls/zfm-industrial-oee-iot-lakehouse)** — *OT/IT Industrial Telemetry, ISO 22400 OEE & Suframa Compliance Lakehouse (`Python`, `DuckDB`, `dbt`, `Parquet`, `FastAPI`, `MCP`)*  
  Purdue/ISA-95 outbound-only DMZ architecture with deterministic Sparkplug B v3.0 / OPC-UA simulation, `SQLite WAL` store-and-forward edge resilience, algebraic `ISO 22400` OEE invariants in `DECIMAL`, Amazon fluvial safety-stock & Suframa PIN/PPB rules, `dbt-duckdb` Medallion marts with `ODCS v3.1` contracts, and SDK/CLI/REST/MCP parity.
- **[`privacy-cleanroom-ai-redteam-kit`](https://github.com/jhsfhtls/privacy-cleanroom-ai-redteam-kit)** — *Data Clean Rooms, Differential Privacy, Ethical AI Auditing & LLM Red Teaming (`Python`, `DuckDB`, `sqlglot`, `scikit-learn`, `SHAP`, `FastAPI`, `MCP`)*  
  Stateless engine combining `HMAC-SHA256` salted PSI clean rooms (`sqlglot` AST firewall on read-only DuckDB, *k*-anonymity), bounded Differential Privacy with `SQLite WAL` hash-chained budget ledger, Fairness/`SHAP`/`AIA-RIPD` auditing, and offline OWASP LLM Top 10 defensive probes via SDK, CLI, FastAPI, and MCP.
- **[`dbt-dataops-governance-engine`](https://github.com/jhsfhtls/dbt-dataops-governance-engine)** — *AI-Accelerated Analytics Engineering & Static SQL/dbt Governance Engine (`Python`, `dbt`, `DuckDB`, `Snowflake`, `Databricks`, `sqlglot`, `FastAPI`, `MCP`)*  
  Zero-execution `sqlglot` AST auditor for SQL and dbt Jinja models, multi-cloud dialect transpiler, automated Medallion scaffolder (`sources.yml`, `stg_*`, `dim_*`/`fct_*`, `ODCS v3.1` contracts), portable dbt project with Slim CI (`state:modified+`), and Python SDK, CLI, FastAPI, and MCP interfaces.
- **[`semantic-bi-nl2sql-gateway`](https://github.com/jhsfhtls/semantic-bi-nl2sql-gateway)** — *dbt Semantic-Layer Compiler, Power BI Codegen & AST-Guarded NL2SQL Gateway (`Python`, `dbt`, `DuckDB`, `sqlglot`, `Power BI`, `FastAPI`, `MCP`)*  
  Deterministic semantic compiler over dbt models and KPI catalogs generating Power BI `DAX`/`TMDL` measures, `Power Query M` scripts, WCAG 2.1 AA themes, and AST-firewalled read-only DuckDB analytical queries (`SELECT`-only, PII blocklist, eval harness)—exposed via Python SDK, CLI, FastAPI, and MCP.
- **[`ops-sla-telemetry-lakehouse`](https://github.com/jhsfhtls/ops-sla-telemetry-lakehouse)** — *Event-Driven Field-Service & Operational SLA Telemetry Lakehouse (`Python`, `DuckDB`, `dbt`, `Parquet`, `FastAPI`, `MCP`)*  
  Idempotent Bronze `SQLite WAL` + watermark CDC to Silver `ZSTD` Parquet and Gold `dbt` incremental marts, tracking dual-calendar (`24x7` vs. business hours) SLA compliance, `99%` SLO multi-window burn rate, `MTTR`/`MTBF`, and dry-run-first alert dispatch via Python SDK, CLI, FastAPI, and MCP.
- **[`finops-capex-revenue-lakehouse`](https://github.com/jhsfhtls/finops-capex-revenue-lakehouse)** — *Financial Planning (CAPEX/OPEX), Receivables Aging & Cloud/AI FinOps Lakehouse (`Python`, `DuckDB`, `dbt`, `Parquet`, `FastAPI`, `MCP`, `Power BI`)*  
  Deterministic synthetic Medallion lakehouse (`seed=42`, zero PII) enforcing `DECIMAL` monetary precision, ODCS v3.1 double-entry contracts, Kimball Star Schema marts in `dbt-duckdb`, BI showcase (Streamlit + Power BI DAX/Star Schema), and 4-interface parity (Python SDK, CLI, FastAPI, MCP).
- **[`public-data-gateway`](https://github.com/jhsfhtls/public-data-gateway)** — *Medallion Lakehouse, dbt Models & API Gateway (`Python`, `DuckDB`, `dbt`, `Parquet`, `FastAPI`, `MCP`)*  
  Modular open-source data platform unifying official Brazilian government datasets and complementary public APIs into `Bronze`/`Silver`/`Gold` `ZSTD` Parquet layers with declarative ODCS v3.1 data contracts, fully documented dbt models, DevSecOps/LGPD safeguards, and automated offline/live test suites—exposed via Python SDK, CLI, REST API, and MCP.
- **[`adventureworks-analytics`](https://github.com/jhsfhtls/adventureworks-analytics)** — *Kimball Star Schema Dimensional Modeling & ELT Pipeline (`dbt Core`, `SQL`, `Databricks`, `Power BI`)*  
  Transforms 60+ raw AdventureWorks ERP tables into tested Staging, Intermediate, and Gold Dimensional Marts (`fct_sales`, `fct_work_orders`, `fct_inventory_snapshots`, `fct_purchases`, `dim_*`) with custom SQL data quality assertions. *(Originally developed for my Analytics Engineering certification and extracted from a personal monorepo).*

---

## 🇧🇷 Sobre Mim (PT-BR)

Sou **Engenheiro de Analytics e Analista de Business Intelligence**, focado em transformar dados operacionais, comerciais e financeiros em modelos dimensionais confiáveis, rotinas ELT automatizadas e painéis gerenciais claros.

- **Trajetória:** Iniciei em 2020 no controle operacional e programação de serviços na **AEGEA Saneamento**. A criação de controles em Excel e Power BI para resolver gargalos das equipes de campo me levou a **duas promoções internas** para a área dedicada de Dados & BI (`Analista Júnior` em 2024 e `Analista Pleno` em 2025) e, em 2026, à consultoria de Analytics Engineering na **Indicium AI**.
- **Stack Principal:** `SQL` • `dbt` • `Databricks` • `Snowflake` • `BigQuery` • `Python` • `PySpark` • `Power BI (DAX, Power Query)` • `Power Automate` • `Git`
- **Entregas Práticas:**
  - **Analytics Engineering (`Indicium AI`):** Desenvolvimento, testes e documentação de modelos ELT modulares (`Staging` ➔ `Intermediate` ➔ `Marts em Star Schema`) em `dbt`, `Snowflake` e `Databricks`. Padronizei templates no dbt, testes de schema e fluxos de código assistidos por IA, reduzindo o tempo de desenvolvimento/refatoração de ~2 semanas para 3 dias por demanda (~78%) e o tempo de execução de queries pesadas em ~45%.
  - **BI Financeiro, Comercial & Automação (`AEGEA Saneamento`):** Automatizei o acompanhamento de orçado vs. realizado (`CAPEX` e `OPEX`) no `Databricks` e `Power BI`, reduzi em ~40% o tempo de preparação do fechamento mensal de planejamento, criei consultas de *aging* de inadimplência em `SQL` que apoiaram as equipes comercial e de campo a elevar em 8% a receita mensal recuperada, e economizei ~20 horas semanais de trabalho manual com fluxos no `Power Automate` e `PowerApps`.

### 📌 Estudos de Caso em Destaque
- **[`multimodal-doc-fiscal-hitl-engine`](https://github.com/jhsfhtls/multimodal-doc-fiscal-hitl-engine)** — *Motor Multimodal de Auditoria Documental & Fiscal com Fila HITL (`Python`, `OCR`, `SQLite WAL`, `FastAPI`, `MCP`)*  
  Pipeline documental stateless em 2 estágios com remoção de EXIF/GPS em memória, validação algébrica estrita em `DECIMAL(18,4)` (Módulo 11 NF-e e PIN ZFM), marcação explícita de incerteza com evidências e fila HITL em `SQLite WAL` com hash-chain `SHA-256` via SDK, CLI, FastAPI e MCP.
- **[`passive-eng-blackbox-explainer`](https://github.com/jhsfhtls/passive-eng-blackbox-explainer)** — *Inteligência Passiva de Engenharia Git/AST & Explicador Verificado de Código (`Python`, `DuckDB`, `AST`, `FastAPI`, `MCP`)*  
  Minerador stateless que transforma histórico Git, ADRs e logs em análises no DuckDB (hotspots, SPOF/silos e risco legado) com explicações determinísticas validadas fisicamente contra arquivos e commits reais via SDK, CLI, FastAPI e MCP.
- **[`transactional-webhook-ledger-gateway`](https://github.com/jhsfhtls/transactional-webhook-ledger-gateway)** — *Gateway Transacional de Webhooks, Ledger Imutável de Partidas Dobradas & Conciliação D+1 (`Python`, `SQLite WAL`, `HMAC`, `FastAPI`, `MCP`)*  
  Gateway com verificação `HMAC-SHA256` em bytes brutos, ledger imutável em `DECIMAL(18,4)` (triggers SQLite + cadeia `SHA-256`), máquina de estados tolerante a eventos fora de ordem, Outbox/DLQ transacional e conciliação multi-fuso (`Manaus`/`SP`/`UTC`).
- **[`core-b2b-showcase-portal`](https://github.com/jhsfhtls/core-b2b-showcase-portal)** — *Portal B2B Offline-First & Sandbox Analítico Dual com DuckDB-Wasm (`Next.js`, `TypeScript`, `DuckDB-Wasm`, `Python`, `Cloudflare Pages`)*  
  Portal PWA stateless que combina sandbox analítico estático em borda (Web Worker DuckDB-Wasm isolado com bloqueio estrito a `SELECT`/`WITH`, `LIMIT 500`, validação `SHA-256` e *watchdog*) com modo opcional via motor local FastAPI, fontes auto-hospedadas, consentimento LGPD *deny-by-default* e acessibilidade WCAG 2.2 AA.
- **[`zfm-industrial-oee-iot-lakehouse`](https://github.com/jhsfhtls/zfm-industrial-oee-iot-lakehouse)** — *Lakehouse de Telemetria Industrial OT/IT, OEE ISO 22400 & Compliance Suframa (`Python`, `DuckDB`, `dbt`, `Parquet`, `FastAPI`, `MCP`)*  
  Arquitetura Purdue/ISA-95 com fronteira DMZ unidirecional, simulação determinística Sparkplug B v3.0 / OPC-UA, resiliência de borda *store-and-forward* em `SQLite WAL`, invariante algébrica de OEE `ISO 22400` em `DECIMAL`, logística fluvial amazônica e regras Suframa PIN/PPB sobre `dbt-duckdb` com contratos `ODCS v3.1` e paridade SDK/CLI/REST/MCP.
- **[`privacy-cleanroom-ai-redteam-kit`](https://github.com/jhsfhtls/privacy-cleanroom-ai-redteam-kit)** — *Data Clean Rooms, Privacidade Diferencial, Auditoria Ética de IA & Red Teaming LLM (`Python`, `DuckDB`, `sqlglot`, `scikit-learn`, `SHAP`, `FastAPI`, `MCP`)*  
  Motor stateless que integra *Data Clean Rooms* (`HMAC-SHA256` PSI, firewall AST `sqlglot` em DuckDB *read-only*, *k*-anonimato), Privacidade Diferencial limitada com *ledger* transacional em `SQLite WAL`, auditoria de justiça algorítmica/`SHAP`/`AIA-RIPD` e sondas defensivas offline OWASP LLM Top 10 via SDK, CLI, FastAPI e MCP.
- **[`dbt-dataops-governance-engine`](https://github.com/jhsfhtls/dbt-dataops-governance-engine)** — *Analytics Engineering Acelerada por IA & Motor de Governança Estática SQL/dbt (`Python`, `dbt`, `DuckDB`, `Snowflake`, `Databricks`, `sqlglot`, `FastAPI`, `MCP`)*  
  Auditor estático AST via `sqlglot` sem execução de queries para SQL e modelos dbt/Jinja, transpilador multi-cloud, scaffolder Medallion automatizado (`sources.yml`, `stg_*`, `dim_*`/`fct_*`, contratos `ODCS v3.1`), projeto dbt portátil com Slim CI (`state:modified+`) e interfaces Python SDK, CLI, FastAPI e MCP.
- **[`semantic-bi-nl2sql-gateway`](https://github.com/jhsfhtls/semantic-bi-nl2sql-gateway)** — *Compilador de Camada Semântica dbt, Codegen Power BI & Gateway NL2SQL com Firewall AST (`Python`, `dbt`, `DuckDB`, `sqlglot`, `Power BI`, `FastAPI`, `MCP`)*  
  Compilador semântico determinístico sobre modelos dbt e catálogo de métricas que gera medidas `DAX`/`TMDL`, scripts `Power Query M`, tema WCAG 2.1 AA para Power BI e consultas analíticas NL2SQL protegidas por firewall AST em DuckDB *read-only*—exposto via Python SDK, CLI, FastAPI e MCP.
- **[`ops-sla-telemetry-lakehouse`](https://github.com/jhsfhtls/ops-sla-telemetry-lakehouse)** — *Lakehouse Event-Driven de Operações de Campo & Telemetria de SLA (`Python`, `DuckDB`, `dbt`, `Parquet`, `FastAPI`, `MCP`)*  
  Ingestão idempotente em `SQLite WAL` (Bronze) com CDC por watermark para Parquet `ZSTD` (Silver) e marts incrementais em `dbt` (Gold), calculando SLA em calendário duplo (`24x7` vs. horário comercial), *error-budget burn rate* (`99%` SLO), `MTTR`/`MTBF` e despacho de alertas em modo *dry-run* padrão via Python SDK, CLI, FastAPI e MCP.
- **[`finops-capex-revenue-lakehouse`](https://github.com/jhsfhtls/finops-capex-revenue-lakehouse)** — *Lakehouse de Planejamento Financeiro (CAPEX/OPEX), Inadimplência & FinOps de Nuvem/IA (`Python`, `DuckDB`, `dbt`, `Parquet`, `FastAPI`, `MCP`, `Power BI`)*  
  Lakehouse Medallion determinístico com dados sintéticos (`seed=42`, zero PII), precisão monetária estrita em `DECIMAL`, contratos ODCS v3.1 de partidas dobradas, Star Schema em `dbt-duckdb`, camada de BI (Streamlit + Power BI DAX/Star Schema) e paridade nas 4 interfaces (Python SDK, CLI, FastAPI e MCP).
- **[`public-data-gateway`](https://github.com/jhsfhtls/public-data-gateway)** — *Medallion Lakehouse, Modelos dbt & API Gateway (`Python`, `DuckDB`, `dbt`, `Parquet`, `FastAPI`, `MCP`)*  
  Plataforma open-source modular que unifica bases públicas governamentais do Brasil e APIs públicas complementares em camadas `Bronze`/`Silver`/`Gold` em Parquet `ZSTD`, com contratos declarativos ODCS v3.1, modelos `dbt` 100% documentados, controles DevSecOps/LGPD e suíte automatizada de testes—exposta via Python SDK, CLI, API REST e servidor MCP.
- **[`adventureworks-analytics`](https://github.com/jhsfhtls/adventureworks-analytics)** — *Modelagem Dimensional Kimball Star Schema & Pipeline ELT (`dbt Core`, `SQL`, `Databricks`, `Power BI`)*  
  Transforma 60+ tabelas brutas do ERP AdventureWorks em camadas Staging, Intermediate e Gold Marts (`fct_sales`, `fct_work_orders`, `fct_inventory_snapshots`, `fct_purchases`, `dim_*`) com testes customizados de qualidade em SQL e relatório Power BI (`.pbix`). *(Desenvolvido originalmente na certificação de Analytics Engineering e extraído de um monorepo pessoal).*
