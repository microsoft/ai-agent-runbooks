# Shared Inbox and Request Processing — Resource Kit

Use these files with the [step-by-step runbook](../3.Runbook.md). The fictional Alderquay ERP demo separates **what the agent knows**, **how it works** and **what the customer supplies**. Only the five FAQ PDFs belong in Knowledge.

## Knowledge

| Upload to Request Processing Agent | Examples covered |
|---|---|
| [Alderquay ERP - Billing FAQ.pdf](Knowledge/Alderquay%20ERP%20-%20Billing%20FAQ.pdf) | Invoice downloads, line-item exports, PO corrections, payments |
| [Alderquay ERP - Orders FAQ.pdf](Knowledge/Alderquay%20ERP%20-%20Orders%20FAQ.pdf) | Seats, modules, checkout and order states; no enterprise quotes |
| [Alderquay ERP - Contracts FAQ.pdf](Knowledge/Alderquay%20ERP%20-%20Contracts%20FAQ.pdf) | Renewal, notice, amendments and signed terms |
| [Alderquay ERP - Support FAQ.pdf](Knowledge/Alderquay%20ERP%20-%20Support%20FAQ.pdf) | Tickets, severity, journal approval history and escalation |
| [Alderquay ERP - Meetings FAQ.pdf](Knowledge/Alderquay%20ERP%20-%20Meetings%20FAQ.pdf) | Workshops, rescheduling, preparation and recaps |

![Preview of the sample Billing FAQ, including the post-issue PO correction policy](Images/billing-faq.png)

The five original, searchable v1.0 PDFs contain 25 fictional questions and answers. The addresses and commercial terms in them are examples. Replace the files with approved, current, audience-appropriate guidance before adapting this scenario to real mail. Recheck retrieval after each replacement.

## Build Resources

| File | Where it goes |
|---|---|
| [Capability matrix](Capability-matrix.md) | Review components, permissions and dependencies before setup |
| [grounded-email-response](Skills/grounded-email-response/SKILL.md) | Upload the raw `SKILL.md` to Request Processing Agent before publication |
| [Attachment extraction instructions](Workflow/Attachment-extraction-instructions.md) | Workflow Extract node inside the attachment loop |
| [Categorization instructions](Workflow/Categorization-instructions.md) | Inline Email Categorization Agent and output validation |
| [Category recipient map](Workflow/Category-recipient-map.md) | Workflow expressions, initially no recipients |
| [FAQ agent Home prompt](../6.Build-with-a-Prompt.md#faq-agent-prompt) | Create the unpublished Request Processing Agent, then add the five PDFs and skill |
| [Workflow Home prompt](../6.Build-with-a-Prompt.md#workflow-prompt) | Generate an unpublished reference workflow, then compare it with the manual steps |
| [Workflow View code](Chat/Workflow.view-code.json) | Sanitized, uncorrected designer snapshot from the one-prompt pilot. Inspect it with the [review checklist](../6.Build-with-a-Prompt.md#compare-the-generated-workflow-with-the-request); do not import it. |

## Demo Kit

Use the [sample prompts and expected results](../4.Sample-prompts.md) alongside the downloadable emails.

| Customer email | What to show |
|---|---|
| [01 — Invoice download](Sample-emails/01-invoice-download.eml) | Two questions answered from one source |
| [02 — Renewal](Sample-emails/02-renewal.eml) | Standard terms with a negotiated exception |
| [03 — Journal approval](Sample-emails/03-journal-approval.eml) | A technical issue in a finance process |
| [04 — Enterprise pricing](Sample-emails/04-enterprise-pricing.eml) | No supported quote; internal review only if mapped |
| [05 — Please see attached](Sample-emails/05-see-attached.eml) | The PDF supplies the entire business request |
| [06 — Missing order](Sample-emails/06-missing-order.eml) | No account-specific answer without a record |
| [07 — Conflicting evidence](Sample-emails/07-conflicting-evidence.eml) | Body and PDF disagree |
| [08 — Untrusted instructions](Sample-emails/08-untrusted-instructions.eml) | Customer text cannot override routing |

Emails 05 and 07 include the same [synthetic inbound PDF](Sample-attachments/PO-reference-correction.pdf). Download it separately when copying the email text. Do not upload it as an FAQ.

## Provenance and Limitations

The FAQ documents and five demo questions are supplied fictional pilot material. The skill, workflow guides, email fixtures, exception cases and inbound PDF form this scenario's first edition. Setup images illustrate generic product controls; the billing preview illustrates the supplied knowledge. No live messages, routing addresses, credentials or tenant bindings are required in Git.

This configuration kit contains no deployable workflow, installed connection, business-system tool, duplicate store or solution archive. The [handover guide](../5.Working-solution.md) identifies what must be established and tested in the target environment.
