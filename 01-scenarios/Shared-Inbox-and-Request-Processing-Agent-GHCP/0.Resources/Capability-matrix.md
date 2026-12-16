# Shared Inbox and Request Processing — Capability Matrix

**Delivery status:** Instructions, a skill and synthetic examples. The maker configures the workflow and agent in Copilot Studio. No tenant execution is implied. Check the [deployment gates](../5.Working-solution.md#release-checklist) before enabling mailbox actions.

| Capability | Component and input → output | Access and effect | Configuration |
|---|---|---|---|
| Receive mail | Office 365 Outlook trigger → message, sender, body and attachment metadata | Workflow connection reads the approved inbox | Choose V3 user or V2 shared trigger, not both |
| Normalize text | Content Conversion: HTML to text → plain body | Processes message content; no mailbox write | Both agent nodes consume this output |
| Inspect files | Get Attachment (V2) by message/file ID → [Extract](Workflow/Attachment-extraction-instructions.md) → `AttachmentEvidence` | Workflow reads non-inline files; no separate file store | Verify file support and completeness; budget per attachment |
| Interpret the topic | [Email Categorization Agent](Workflow/Categorization-instructions.md) → one validated label | Inline, no tools or knowledge | Allowlist eight values, otherwise `Needs review` |
| Categorize | Assigns an Outlook category → original message | Separate mailbox write; preserve other labels | Verify target mailbox and read state |
| Prepare reply | Request Processing Agent with [grounded-email-response](Skills/grounded-email-response/SKILL.md) → `DRAFT: …` or `NO_DRAFT` | Searches the five [FAQs](README.md#knowledge), no mailbox rights required by the skill | Publish the agent for the workflow call; verify search across topics |
| Save for review | Draft an email message → unsent message ID | Workflow writes to Drafts, not Sent Items | Only after positive format and sender checks; qualify shared writes separately |
| Route to reviewer | [Embedded map](Workflow/Category-recipient-map.md) and Forward an email (V2) → original to approved internal mailbox | Separate outbound action, may disclose attachments | Off by default. Requires mail policy, reviewer and authorized content |
| Local review | Inbox owner → review or manual response | Human with appropriate mailbox permissions | Required even with forwarding enabled; monitor failed runs separately |
| Business evidence | [Order lookup contract](../2.Architecture.md#optional-business-system-lookup) → scoped status | Optional read-only backend; no account changes | Not included; requires independent authorization and current data |

## Operating Boundaries

| Decision | Enforced by |
|---|---|
| Which questions need evidence and which guidance applies? | Agent instructions, skill and configured knowledge; inspect retrieved passages |
| May the agent send, forward, change a record or pick a recipient? | No such tools assigned. Only the workflow has mailbox actions. |
| May the workflow forward to this address? | Approved routing configuration plus Exchange policy. A prompt, contact in a PDF or model score is not permission. |
| May a customer receive this draft? | Human reviewer checks the question, evidence, recipient and applicable policy before manually sending |
| May another run repeat a write? | Pilot operator reconciliation; require durable duplicate protection before scale |

The default profile excludes autonomous customer replies, moving or deleting mail, Reply All, public web search, cross-request memory, external delegation and business-record changes. A category assignment does not imply permission to forward.

[Architecture](../2.Architecture.md) · [Mailbox setup](../3.Runbook.md#phase-1-prepare-outlook) · [Acceptance cases](../4.Sample-prompts.md#acceptance-cases)
