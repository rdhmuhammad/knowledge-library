---
title: App Blueprint and Technical Architecture Documentation Pattern
tags: patterns, documentation, blueprint, architecture, diagrams, drawio, system-design
when: writing or generating system blueprints, technical documentation, architecture documents, or ERD/flowchart diagrams
---

# App Blueprint and Technical Architecture Documentation Pattern

A structured methodology for producing comprehensive system blueprints, method & diagram documents (`.docx` + `.pdf`), and multi-page editable `.drawio` diagrams derived strictly from application source code.

## 1. Core Principles

1. **Ground Truth in Code Only**: Every module name, endpoint route, table, column, status code, formula, port, and configuration must be extracted from actual source code, database migrations, configuration files, or existing repository documents. **JANGAN** invent unverified details.
2. **Read Directly from Target Branch**: Inspect branch references without modifying shared workspaces (e.g. `git show origin/<branch>:<path>`, `git grep <pattern> origin/<branch>`).
3. **Commit Traceability**: Record exact commit hashes of each inspected repository on document cover pages.
4. **Transparent Status Reporting**:
   - Features designed but unbuilt are explicitly labeled as **"Not Yet Implemented"** alongside their target delivery phase.
   - Partially implemented features (e.g. UI menu exists but API logic is unlinked) must be documented as **"Findings from Code"** callouts.
5. **Three Core Deliverables**:
   - **Blueprint Document (`.docx` + `.pdf`)**: System overview, architecture, module breakdown, domain features, external integrations, data models, workflows, and roadmap.
   - **Methods & Diagrams Document (`.docx` + `.pdf`)**: Flowcharts, state machine diagrams, sequence diagrams, ERD, and deployment topology with explanatory prose.
   - **Editable Diagram File (`<app-name>.drawio`)**: Multi-page diagram corresponding 1-to-1 with the chapters in the Methods & Diagrams document.

## 2. Blueprint Document Structure (`references/blueprint-outline.md`)

| Chapter | Content | Source in Codebase |
|---|---|---|
| **1. Executive Summary** | System purpose, target users, application inventory table (App, Stack, Users, Role), high-level process summary, implementation status callout | README, build files (`settings.gradle`, `package.json`), repo tree |
| **2. Architecture and Modules** | Architecture diagram, system tiers (frontend, API, DB, jobs, external integrations), module breakdown table | Gradle subprojects, monorepo packages, `module.js`, controllers |
| **3. Cross-Module Rules** | Multi-tenancy isolation (`company_id`), type guards, role and permission model, auth filters and interceptors | Interceptors, security filters, role/permission enums |
| **4 to N. Business Domains** | One chapter per core domain (e.g. B2C, B2B, Orders, Payments): settings, rules/formulas, state transitions, key endpoints, gap callouts | Domain services, entities, migrations, calculation helpers, status enums |
| **N+1. External Integrations** | Client authentication, rate limits, endpoint contracts, outbound webhooks, signatures, error codes | Integration configs, public controllers, outbox tables |
| **N+2. Data Model** | Table prefix taxonomy, domain table groups and migrations; full ERD linked to Methods & Diagrams doc | Flyway / Liquibase migrations, JPA entities |
| **N+3. End-to-End Workflows** | Workflow diagrams, matrix of process stages across business variants (e.g. B2C vs B2B) | Cross-domain service interactions |
| **N+4. Security & Operations** | Role catalog, audit trails, scheduled cron jobs table, delivery phase roadmap | `@Scheduled` jobs, audit logs, deployment configs |

## 3. Methods & Diagrams Document Structure (`references/method-diagram-outline.md`)

| Chapter | Content | Visual Diagram Type |
|---|---|---|
| **1. How to Read** | Guide to reading documents; drawio page index mapping table (`[Page, Content, Chapter]`) | Index Table |
| **2. Architecture** | System architecture and module boundaries with layer descriptions | Block / Architecture Node Diagram |
| **3. Process Flowcharts** | End-to-end user workflows and branching decision gates (validations, approvals) | Flowchart (start, decision, edges with yes/no) |
| **4. State Diagrams** | Lifecycle state transitions for core business entities (Orders, Invoices) | State Diagram (`node` with status, action transitions) |
| **5. Sequence Diagrams** | Step-by-step interactions for critical workflows (checkout, external payment, approval chains) | Sequence Diagram (lifelines, sync/async messages, notes) |
| **6. Entity-Relationship (ERD)**| Core and domain-specific ERDs; highlight root tables, ledgers, foreign keys | ERD Table (tables with PK/FK indicators, color-coded domains) |
| **7. Deployment Topology** | Deployment topology and infrastructure table (ports, images, memory limits, DNS) | Deployment Infrastructure Diagram |

## 4. Diagram and Document Generation Workflow

1. **Fact Gathering**: Systematically map repo boundaries, API surfaces, database migrations, scheduled jobs, and domain models.
2. **Diagram Modeling (`dg.py`)**: Script diagrams programmatically using SVG and mxfile generators (`Diagram.node`, `table`, `edge`, `sequence`). Render to SVG/PNG and verify labels/layout.
3. **Document Compilation (`doclib.js`)**: Assemble structured block lists (`h1`, `h2`, `p`, `table`, `img`, `note`, `code`) into `.docx` and HTML.
4. **PDF Generation**: Render HTML to PDF using headless Chrome (`--print-to-pdf`).
5. **Quality Verification**:
   - Every diagram image must have zero text clipping or overlapping lines.
   - Unbuilt features and architectural gaps are explicitly stated as findings.
   - Drawio page sequence exactly mirrors the document chapter order.
