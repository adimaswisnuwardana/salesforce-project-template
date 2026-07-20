# Salesforce DX Project Template with AI-Powered Skills

This is a **Salesforce DX project template** integrated with **Salesforce AI Developer & Architecture Skills** — a comprehensive set of coding rulesets, patterns, and reference guides designed to make AI coding assistants (GitHub Copilot, Cline, Cursor, Claude Code, Windsurf, etc.) Salesforce-aware.

Turn any AI coding tool into a Salesforce expert that follows platform best practices, governor limits, security rules, and the Well-Architected Framework — out of the box.

---

## 📋 Prerequisites

Before you start, make sure you have:

- **Salesforce CLI** — Download from [developer.salesforce.com/tools/salesforcecli](https://developer.salesforce.com/tools/salesforcecli). See [Install Salesforce CLI](https://developer.salesforce.com/docs/atlas.en-us.sfdx_setup.meta/sfdx_setup/sfdx_setup_install_cli.htm) for details.
- **VS Code with Salesforce Extension Pack** — See [Installation Instructions](https://developer.salesforce.com/docs/platform/sfvscode-extensions/guide/install.html) for details.
- **A development org** — Sign up for a free Developer Edition org [here](https://developer.salesforce.com/signup).
- **Dev Hub enabled** (optional, required to create scratch orgs) — Enable Dev Hub in your development org under Setup > Dev Hub. See [Provide Developers Access to Salesforce DX Tools](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_setup_dx_tools.htm).

---

## 🚀 Getting Started

### 1. Clone This Template

```bash
git clone <your-repo-url> my-salesforce-project
cd my-salesforce-project
```

### 2. Authorize a Salesforce Org

```bash
sf org login web -a myDevOrg
```

### 3. Create a Scratch Org (if using Dev Hub)

```bash
sf org create scratch -f config/project-scratch-def.json -a myScratchOrg
```

### 4. Deploy Metadata

```bash
sf project deploy start -d force-app
```

### 5. Open Your Org

```bash
sf org open
```

---

## 📁 Project Structure

```
salesforce-project-template/
├── .github/
│   ├── copilot-instructions.md          # 🔹 Main orchestrator — tells AI tools which skills to load
│   ├── Blogs/
│   │   ├── salesforce-apex-coding-rules.md    # 🔹 1,000+ lines of Apex standards
│   │   └── salesforce-lwc-coding-rules.md     # 🔹 1,500+ lines of LWC standards
│   └── skills/
│       ├── salesforce-developer/              # 🔹 Developer skill (SKILL.md + 9 references)
│       │   ├── SKILL.md
│       │   ├── evaluations/
│       │   └── references/
│       │       ├── apex-patterns.md
│       │       ├── soql-optimization.md
│       │       ├── lwc-guide.md
│       │       ├── api-integration.md
│       │       ├── flows-automation.md
│       │       ├── security-sharing.md
│       │       ├── deployment-devops.md
│       │       ├── agentforce-ai.md
│       │       └── formulas-validation.md
│       └── salesforce-architect-skill/         # 🔹 Architecture skill (SKILL.md + references)
│           ├── SKILL.md
│           ├── evaluations/
│           └── references/
│               ├── data-model-patterns.md
│               ├── integration-patterns.md
│               └── well-architected-checklist.md
├── .clinerules                              # 🔹 Instructions for Cline AI assistant
├── AGENTS.md                                # 🔹 Universal AI assistant instructions
├── force-app/
│   └── main/
│       └── default/
│           ├── applications/
│           ├── aura/
│           ├── classes/
│           ├── contentassets/
│           ├── flexipages/
│           ├── layouts/
│           ├── lwc/
│           ├── objects/
│           ├── permissionsets/
│           ├── staticresources/
│           ├── tabs/
│           └── triggers/
├── config/
│   └── project-scratch-def.json
├── manifest/
│   └── package.xml
├── scripts/
│   ├── apex/
│   └── soql/
├── sfdx-project.json
└── package.json
```

Directories marked with 🔹 contain the AI skill files.

---

## 🤖 AI Assistant Integration

This template includes skill files that work with multiple AI coding assistants:

| Tool | How It Works |
|------|-------------|
| **GitHub Copilot** (VS Code, JetBrains) | Auto-reads `.github/copilot-instructions.md` |
| **Cline** | Auto-reads `.clinerules` in project root |
| **Cursor** | Copy rulesets to `.cursor/rules/` with glob frontmatter |
| **Claude Code** | Reads `CLAUDE.md` in project root |
| **Windsurf** | Reads `.windsurfrules` in project root |
| **Any AI Tool** | Reads `AGENTS.md` in project root (universal) |

### How Skills Work Together

The `.github/copilot-instructions.md` file orchestrates everything with a mandatory workflow:

1. Read the relevant **SKILL.md file(s)** → architecture & development patterns
2. Read the relevant **RULESET file(s)** → detailed coding standards from `Blogs/`
3. Read the matching **REFERENCE file(s)** → deep-dive guides for specific tasks
4. Generate code that follows **ALL rules** from skills, rulesets, and references

### What AI Assistants Will Follow

- **Bulkified Apex** — No SOQL/DML in loops, proper trigger frameworks, Map-based patterns
- **Secure by Default** — `with sharing`, `WITH SECURITY_ENFORCED`, CRUD/FLS checks
- **Governor-Limit Safe** — Complete limits awareness, efficient query patterns
- **LWC Best Practices** — `lwc:if`/`lwc:else`, `CustomEvent`, `NavigationMixin`
- **Modern Apex** — User Mode DML, `switch on`, Queueable, `Assert` class
- **Architecture Guidance** — Well-Architected Framework, integration patterns

---

## 🧪 Common Salesforce CLI Commands

| Command | Description |
|---------|-------------|
| `sf org login web` | Authorize an org |
| `sf org open` | Open your org in a browser |
| `sf org create scratch` | Create a scratch org |
| `sf project deploy start` | Deploy metadata to your org |
| `sf project retrieve start` | Retrieve metadata from your org |
| `sf template generate <artifact>` | Scaffold new components |
| `sf apex run test` | Run Apex tests |
| `sf apex run` | Execute anonymous Apex |
| `sf data query` | Query data via SOQL |
| `sf alias set <name>=<value>` | Set an alias |

---

## 🏗️ Core Architecture Principles

The skills enforce these Salesforce development principles:

- **Layer order**: Trigger → Handler → Service → Selector
- **Sharing**: `with sharing` by default; `without sharing` only with documented reason
- **Bulkification**: Never SOQL, DML, or callouts in loops
- **API Version**: 66.0 (Spring '26) for all new components
- **Testing**: 95%+ Apex test coverage with `@testSetup`, never `@SeeAllData=true`
- **LWC**: `lwc:if`/`lwc:else`, `@api`/`CustomEvent` communication, `NavigationMixin`

---

## 📚 Additional Resources

- [Salesforce DX Developer Guide](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/)
- [Salesforce CLI Command Reference](https://developer.salesforce.com/docs/atlas.en-us.sfdx_cli_reference.meta/sfdx_cli_reference/)
- [Salesforce VS Code Extensions Documentation](https://developer.salesforce.com/tools/vscode/)
- [Agentforce Vibes Developer Guide](https://developer.salesforce.com/docs/platform/einstein-for-devs/guide/einstein-overview.html)
- [Apex Developer Guide](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/)
- [Lightning Web Components Developer Guide](https://developer.salesforce.com/docs/platform/lwc/guide/)

---

## 📄 License

This project is based on the [Copilot-Skills-Salesforce](https://github.com/SalesforceDiariesBySanket/Copilot-Skills-Salesforce) repository by Sanket Kumar, licensed under MIT.