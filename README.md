# Enterprise SDLC + ADLC Pipeline (`enterprise-sdlc-adlc`)

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](./orchestrator.json)
[![Version](https://img.shields.io/badge/version-v1.0.0-green.svg)](./CHANGELOG.md)
[![Type](https://img.shields.io/badge/type-orchestrations-purple.svg)](https://marketplace.ostrojs.com/orchestrations/enterprise-sdlc-adlc)
[![Category](https://img.shields.io/badge/category-enterprise--sdlc-orange.svg)](https://marketplace.ostrojs.com/orchestrations/enterprise-sdlc-adlc)
[![Marketplace](https://img.shields.io/badge/Marketplace-orchestrations%2Fenterprise--sdlc--adlc-0ea5e9.svg)](https://marketplace.ostrojs.com/orchestrations/enterprise-sdlc-adlc)
[![Team](https://img.shields.io/badge/team-%40OstroCowork%2Forchestrations-181717.svg)](https://github.com/OstroCowork)

> 4-stage enterprise pipeline: Architecture Plan -> Full-Stack Implementation -> Security Audit -> Vitest Verification.

- **Marketplace**: [https://marketplace.ostrojs.com/orchestrations/enterprise-sdlc-adlc](https://marketplace.ostrojs.com/orchestrations/enterprise-sdlc-adlc)
- **Maintainer Team**: `@OstroCowork/orchestrations`

## Governance & Execution Mode

| Field | Value |
| :--- | :--- |
| **Execution Mode** | `pipeline` (`entryStageId: "architecture"`, 4 stages) |
| **Audience** | `system_only` |
| **Publisher Tier** | `official_optional` |
| **Removable** | `true` |

## Pipeline Stages

| Stage | Name | Role / Agent | Responsibilities / Gate | Parallel / Retry Settings |
| :--- | :--- | :--- | :--- | :--- |
| `architecture` | 1. Architecture & Contracts | `principal-solid-architect`<br>Skills: `solid-typescript-architect` | Analyze requirements, inspect relevant files, and produce a concise SOLID implementation blueprint. Next: `implementation` | `kind: sequential` · `enabled: true` · `maxAgents: 1` · no retry override configured |
| `implementation` | 2. Modular Implementation | `senior-fullstack-engineer`, `frontend-ui-craftsman`<br>Skills: `solid-typescript-architect`, `react-chunk-ui-architect` | Implement the approved blueprint cleanly within strict file line budgets and zero TypeScript errors. Next: `security_gate` | `kind: parallel` · `enabled: true` · `maxAgents: 2` · no retry override configured |
| `security_gate` | 3. Zero-Trust Security Gate | `security-isolation-auditor`<br>Skill: `secure-api-and-sql-guard` | **Gate:** Audit all modified files for security, SQL safety, secret isolation, and governance compliance. Next: `verification` | `kind: gate` · `enabled: true` · `maxAgents: 1` · no retry override configured |
| `verification` | 4. Build & Vitest Verification | `qa-verification-engineer`<br>Skill: `automated-vitest-verification` | Run type-check and targeted Vitest tests to verify zero regressions. Next: *(terminal)* | `kind: sequential` · `enabled: true` · `maxAgents: 1` · no retry override configured |

## Package Files

| File | Purpose |
| :--- | :--- |
| `orchestrator.json` | Orchestration manifest, 4-stage pipeline definition, and repository metadata |
| `README.md` | Package documentation |
| `CHANGELOG.md` | Version release history |

## Install

```text
ostro-cowork://install?type=orchestrations&slug=enterprise-sdlc-adlc&repo=https://github.com/OstroCowork/enterprise-sdlc-adlc
```

---

© 2026 Amar Kumar Singh (OstroJS / Ostro Cowork) — Apache-2.0
