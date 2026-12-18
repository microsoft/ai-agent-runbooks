# What is AI Agent Runbooks?

## Overview

**AI Agent Runbooks** is an open, community-driven repository hosted on GitHub, designed to accelerate the delivery of production-ready AI Agent solutions built on Microsoft technologies.

This repository was born from real-world delivery experience across enterprise engagements where Microsoft Cloud Solution Architects and Technical Specialists identified a recurring need: structured, reusable, and validated guidance for building AI Agents at scale.

Rather than starting from scratch on every engagement, AI Agent Runbooks packages proven delivery knowledge into a consistent, navigable format — so teams can focus on customization and business value, not on rediscovering foundational patterns.

---

## What is an AI Agent Runbook?

An **AI Agent Runbook** is a structured, end-to-end implementation guide for a specific AI Agent use case. It is designed to take a delivery team from concept to production with a clear, repeatable process.

Each runbook is purpose-built around a real-world business scenario and includes all the assets necessary to understand, design, build, and deploy an AI Agent in an enterprise environment.

### Runbook Components

| Component | Description |
|-----------|-------------|
| **Overview** | Business context, objectives, target users, and expected outcomes of the agent scenario |
| **Architecture** | Solution architecture diagrams, technology stack, integration points, and data flow |
| **Runbook** | Step-by-step implementation instructions covering configuration, development, testing, and deployment |
| **Sample Prompts** | Validated prompt examples for agent topics, trigger phrases, and conversation flows |

---

## Supported Platforms

AI Agent Runbooks provides guidance across the following Microsoft AI platforms:

| Platform | Description |
|----------|-------------|
| **Microsoft Copilot Studio** | Low-code platform for building, testing, and deploying conversational AI agents and copilots across Microsoft 365 and custom channels; agents run on the standard, Microsoft Copilot, or Customer Conversation harness |
| **Azure AI Foundry** | Enterprise-grade platform for building, evaluating, and deploying custom AI models and agent solutions using Azure OpenAI and Azure AI services |
| **Microsoft 365 Copilot** | Native AI experience embedded in Microsoft 365 apps; extended through declarative agents and Copilot extensibility scenarios |

---

## Agent Taxonomy

The repository organizes AI Agent scenarios by business domain and agent type. The following taxonomy reflects the categories currently covered or planned within this repository:

| Domain | Agent Name | Description |
|--------|------------|-------------|
| Human Resources | HR Onboarding Agent | Guides new employees through onboarding tasks, policy acknowledgments, and first-day workflows |
| Human Resources | [HR Onboarding Agent with GHCP Harness](../01-scenarios/HR-Onboarding-Agent-Microsoft-Copilot-Harness/1.Overview.md) | Normal HR conversation, onboarding plans and connected user-mailbox replies using two GHCP skills and an Outlook workflow; development walkthrough with explicit operational limitations |
| Human Resources / IT | [Employee Self-Service Agent with Microsoft Copilot Harness](../01-scenarios/Employee-Self-Service-Agent-Microsoft-Copilot-Harness/1.Overview.md) | SharePoint and ServiceNow knowledge plus nine own-record ServiceNow/Workday starter skills, including home-phone updates and standard time off; authoring blueprint, not a deployed integration |
| IT Service Management | [IT Service Desk Insights Agent with GHCP Harness](../01-scenarios/IT-Service-Desk-Insights-Agent-Microsoft-Copilot-Harness/1.Overview.md) | Blueprint for knowledge-guided investigation and independently enabled ServiceNow incident actions, with optional Dynamics Customer Service handoff; skill definitions and proposed acceptance cases, not a tenant-tested agent |
| Finance | [Autonomous Invoice Orchestration Agent with GHCP Harness](../01-scenarios/Autonomous-Invoice-Orchestration-Agent-Microsoft-Copilot-Harness/1.Overview.md) | Email-triggered PDF invoice extraction into Dataverse, then approval or Finance review, using one GHCP skill and two Workflows flows |
| Legal Operations | [Contract Review with GitHub Copilot Harness](../01-scenarios/Contract-Review-Agent-Microsoft-Copilot-Harness/1.Overview.md) | Copilot Studio reference design for evidence-linked contract comparison and approved fallback drafts, with mandatory qualified counsel review |
| Compliance | [Compliance Self-Inspection Agent](../01-scenarios/Compliance-Self-Inspection-Agent/1.Overview.md) | Draft runbook for employee-initiated checks of their own OneDrive and Outlook content, personal attention ratings, and metadata-only completion reporting to Legal |

See the [scenario catalog](../01-scenarios/README.md) for the complete current list. For adaptive execution inside Copilot Studio, see the [GitHub Copilot Harness Execution pattern](../02-patterns/Adaptive-Execution-Microsoft-Copilot-Harness/Adaptive-Execution-Microsoft-Copilot-Harness.md). Titles that use *GHCP* or *GitHub Copilot Harness* predate the [naming convention](#naming-convention).

---

## How to Navigate This Repository

The repository is organized into four top-level directories. Each directory serves a distinct purpose in the delivery journey:

```
ai-agent-runbooks/
├── 00-overview/          → Repository philosophy, structure, agent taxonomy, and navigation guide
├── 01-scenarios/         → Pre-built AI Agent runbooks organized by business domain
├── 02-patterns/          → Reusable technical patterns, design principles, and best practices
└── 03-references/        → Templates, architecture references, and external resources
```

| Directory | Purpose | Start Here If... |
|-----------|---------|-----------------|
| `00-overview/` | Understand the repository's goals, structure, and how to use it effectively | You are new to this repository |
| `01-scenarios/` | End-to-end runbooks for specific AI Agent use cases | You want to build a specific agent |
| `02-patterns/` | Technical building blocks: RAG patterns, multi-agent orchestration, Copilot Studio best practices | You need implementation patterns |
| `03-references/` | Supplementary materials, external links, and reusable templates | You need reference materials |

---

## Naming Convention

Agents built in Microsoft Copilot Studio run on a **harness**: the runtime between the model and the agent's configuration. The harness affects features, channels, and billing, so scenario and pattern names state it whenever the content depends on it. Apply this convention to new scenarios and patterns, and when you rename existing ones.

| Content | Title | Folder name |
|---------|-------|-------------|
| Scenario (`01-scenarios/`) | `<Agent scenario name> with <Harness type>` | `<Agent-Scenario-Name>-<Harness-Type>/` |
| Pattern (`02-patterns/`) | `<Pattern name> with <Harness type>` | `<Pattern-Name>-<Harness-Type>/` |

Use the harness types as named in [Harnesses in Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/harnesses-overview) on Microsoft Learn:

| Harness type (Microsoft Learn term) | Best for | Title suffix | Folder suffix |
|-------------------------------------|----------|--------------|---------------|
| Microsoft Copilot harness ([formerly GitHub Copilot harness](https://www.microsoft.com/en-us/copilot/blog/copilot-studio/the-github-copilot-harness-in-copilot-studio-is-now-the-microsoft-copilot-harness/)) | Complex, multi-step business processes | `with Microsoft Copilot Harness` | `-Microsoft-Copilot-Harness` |
| Customer Conversation harness | Customer-facing, contact-center-style scenarios over voice and chat | `with Customer Conversation Harness` | `-Customer-Conversation-Harness` |
| Standard harness | Rule-based agents and structured conversations | None (default) | None |

### Rules

- **Name first, harness last.** Start with what the agent or pattern does, so the title is meaningful even without the suffix. Scenario names end in `Agent`, followed by the harness suffix.
- **Official terms only.** Don't use abbreviations or former names, such as `GHCP` or `GitHub Copilot Harness`, in titles, folder names, or link text. In body text, use Microsoft Learn casing (*Microsoft Copilot harness*); mention the former name once if it helps search.
- **Add a suffix only when the harness matters.** Omit it for the standard harness, for patterns that compare harnesses (such as `Copilot-Studio-Harness-Selection`), and for products without a harness choice, such as Microsoft 365 Copilot Cowork (`-Cowork-Agent`).
- **One name everywhere.** Use the same title in document headings, README catalogs, and link text. The folder name uses the same words in Title-Case-With-Hyphens, without `with`.

### Examples

| Content | ✅ Use | ❌ Avoid |
|---------|--------|---------|
| Scenario | HR Onboarding Agent with Microsoft Copilot Harness<br>`HR-Onboarding-Agent-Microsoft-Copilot-Harness/` | HR Onboarding Agent with GHCP Harness<br>`HR-Onboarding-Agent-GHCP/` (abbreviation) |
| Scenario | Contract Review Agent with Microsoft Copilot Harness<br>`Contract-Review-Agent-Microsoft-Copilot-Harness/` | Contract Review with GitHub Copilot Harness<br>`Contract-Review-GitHub-Copilot-Harness-Agent/` (former name, harness in the middle) |
| Scenario on the standard harness | HR Onboarding Agent<br>`HR-Onboarding-Agent/` | HR Onboarding Agent with Standard Harness (unnecessary suffix) |
| Pattern | Document Generation with Microsoft Copilot Harness<br>`Document-Generation-Microsoft-Copilot-Harness/` | Microsoft Copilot Harness Document Generation<br>`Microsoft-Copilot-Harness-Document-Generation/` (harness first) |

> 📌 **Note:** [Employee Self-Service Agent with Microsoft Copilot Harness](../01-scenarios/Employee-Self-Service-Agent-Microsoft-Copilot-Harness/1.Overview.md) and the other Microsoft Copilot harness scenarios and patterns follow this convention. Their folders were renamed from earlier names that used *GHCP* or *GitHub Copilot Harness*.

---

## Contributing

This project welcomes contributions and suggestions from the community. Most contributions require you to agree to a **Contributor License Agreement (CLA)**, which confirms that you have the right to grant us the rights to use your contribution.

For details, visit [https://cla.opensource.microsoft.com](https://cla.opensource.microsoft.com).

When you submit a pull request, a CLA bot will automatically determine whether you need to provide a CLA and will decorate the PR with the appropriate status check or comment. Simply follow the instructions provided by the bot. You only need to complete this process once across all repositories using our CLA.

This project has adopted the [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/).
For more information, see the [Code of Conduct FAQ](https://opensource.microsoft.com/codeofconduct/faq/) or contact [opencode@microsoft.com](mailto:opencode@microsoft.com) with any additional questions or comments.

---

## Disclaimer

> **Please read the following disclaimers carefully before using any content in this repository.**

### 1. Content Accuracy and Currency

The content, configurations, architecture diagrams, and implementation guidance included in this repository reflect information and product capabilities available **at the time of authoring**. Microsoft products and services — including Microsoft Copilot Studio, Azure AI Foundry, and Microsoft 365 Copilot — are continuously updated, and **features, interfaces, APIs, and behaviors may change** without notice following a product update or release.

Users are responsible for verifying that the guidance in this repository remains applicable and accurate against the current version of the relevant Microsoft products and services before use in any project or production environment.

### 2. No Microsoft Support

This repository is a **community-driven project** and is **not an officially supported Microsoft product**. Content is contributed and maintained by Microsoft employees and community members acting in a voluntary capacity.

**Microsoft Support (CSS) does not provide assistance, troubleshooting, or incident response** for issues arising from the use of content in this repository. For official product support, please use the [Microsoft Support portal](https://support.microsoft.com) or your designated Microsoft support channel.

### 3. Deployment Responsibility

Any deployment of AI Agent solutions derived from or informed by the content in this repository is **the sole responsibility of the customer or user performing the deployment**. This includes, but is not limited to:

- Ensuring compliance with applicable laws, regulations, and organizational policies
- Validating configurations, integrations, and data handling practices in your target environment
- Managing access controls, security configurations, and data privacy requirements
- Testing and validating agent behavior prior to production release

Microsoft and the contributors to this repository **assume no liability** for any damages, data loss, service disruption, or compliance violations resulting from the use or deployment of content from this repository.

### 4. General Use at Own Risk

This repository is provided **"as-is"**, without warranty of any kind, express or implied. The authors and contributors make no representations or guarantees regarding the completeness, reliability, suitability, or availability of any content within this repository for any particular purpose. **Use of this repository and its contents is entirely at your own risk.**

---

## Trademarks

This project may contain trademarks or logos for projects, products, or services. Authorized use of Microsoft trademarks or logos must comply with [Microsoft's Trademark & Brand Guidelines](https://www.microsoft.com/en-us/legal/intellectualproperty/trademarks/usage/general).

Use of Microsoft trademarks or logos in modified versions of this project must not cause confusion or imply Microsoft sponsorship. Any use of third-party trademarks or logos is subject to the policies of those respective third parties.
