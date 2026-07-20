# Salesforce AI Coding Assistant Instructions

This file provides AI coding assistants with comprehensive Salesforce development guidance. It references the extensive skill files and coding rulesets in the `.github/` directory.

## ⚡ Mandatory: Read Before Generating Code

Before generating any Salesforce code, you MUST read the relevant files below:

### Skills
- **Salesforce Developer** (Apex, LWC, SOQL, triggers, testing, etc.): `.github/skills/salesforce-developer/SKILL.md`
- **Salesforce Architect** (architecture, solution design, integrations): `.github/skills/salesforce-architect-skill/SKILL.md`

### Coding Rulesets
- **Apex Coding Rules** (bulkification, SOQL, DML, triggers, async, security, testing): `.github/Blogs/salesforce-apex-coding-rules.md`
- **LWC Coding Rules** (templates, JS, wire, events, navigation, Jest): `.github/Blogs/salesforce-lwc-coding-rules.md`

### Reference Files
- **Apex patterns, triggers, async, JSON**: `.github/skills/salesforce-developer/references/apex-patterns.md`
- **SOQL/SOSL optimization, LDV, cursors**: `.github/skills/salesforce-developer/references/soql-optimization.md`
- **LWC guide, dynamic components**: `.github/skills/salesforce-developer/references/lwc-guide.md`
- **API integrations (REST/Bulk/SOAP)**: `.github/skills/salesforce-developer/references/api-integration.md`
- **Flows and automation**: `.github/skills/salesforce-developer/references/flows-automation.md`
- **Security, sharing, CRUD/FLS**: `.github/skills/salesforce-developer/references/security-sharing.md`
- **Deployment, DevOps, CI/CD**: `.github/skills/salesforce-developer/references/deployment-devops.md`
- **Agentforce, AI agents, Prompt Builder**: `.github/skills/salesforce-developer/references/agentforce-ai.md`
- **Formulas and validation rules**: `.github/skills/salesforce-developer/references/formulas-validation.md`
- **Data model patterns, LDV, data skew**: `.github/skills/salesforce-architect-skill/references/data-model-patterns.md`
- **Integration patterns, API selection**: `.github/skills/salesforce-architect-skill/references/integration-patterns.md`
- **Well-Architected checklist**: `.github/skills/salesforce-architect-skill/references/well-architected-checklist.md`

## Core Architecture Principles

- **Layer order**: Trigger → Handler → Service → Selector
- **Sharing**: `with sharing` by default; `without sharing` only with documented reason
- **Bulkification**: Never SOQL, DML, or callouts in loops
- **API Version**: 66.0 (Spring '26) for all new components
- **Testing**: 95%+ Apex test coverage with `@testSetup`, never `@SeeAllData=true`
- **LWC**: `lwc:if`/`lwc:else`, `@api`/`CustomEvent` communication, `NavigationMixin`

## Critical Apex Rules

- Use **User Mode** for all new DML/SOQL (API 60.0+)
- Prefer **Queueable** over `@future` for async code
- Never hardcode IDs — use Custom Metadata or Custom Labels
- Use `switch on` instead of long `if-else` chains
- Use `Assert` class instead of `System.assert`

## Critical LWC Rules

- Use `lwc:if`/`lwc:elseif`/`lwc:else` — never legacy `if:true`/`if:false`
- Event names are **lowercase only**
- Use `NavigationMixin` — never `window.location.href`
- Wire service for reads; imperative Apex with `async/await` for DML