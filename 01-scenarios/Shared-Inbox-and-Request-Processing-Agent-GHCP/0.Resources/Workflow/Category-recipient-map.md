# Category recipient map

Use one **Compose** action named `Category recipient map` in the workflow. Paste this into the **Expression** editor. This is an object keyed by exact labels, not a string for the model to interpret. All destinations start disabled.

```text
json('{"Invoices & payments":"","Orders":"","Contracts":"","Support":"","Meetings":"","Newsletters":"","Other":"","Needs review":""}')
```

For the pricing demo only, change the value of `Orders` to the address of one approved internal test reviewer. Leave the other values blank. Keep the source inbox, automatic responders and any group that reroutes to the source out of the map. The mapping is part of the workflow; there is no personal workbook or OneDrive dependency.

### Resolve the destination

In the shared fallback branch, add **Compose** named `Recipient`:

```text
trim(coalesce(outputs('Category_recipient_map')?[variables('Category')],''))
```

`Category` is the validated string variable, not raw agent output. If the designer gave the mapping action a different internal name, use its **Outputs** token in place of `outputs('Category_recipient_map')`.

### Gate the forward

For a single pilot reviewer, initialize a string variable `ApprovedReviewer` to an empty string. After approval, set it separately to the same controlled test address. In **Condition**, use:

```text
and(not(empty(outputs('Recipient'))),equals(toLower(outputs('Recipient')),toLower(trim(variables('ApprovedReviewer')))))
```

| Result | Action |
|---|---|
| True, and the original including attachments is approved for that recipient | **Forward an email (V2)**: trigger **Message Id**, **To** = `Recipient`. Set **Original Mailbox Address** only for a shared mailbox. |
| False because key is missing, blank or whitespace | End without forwarding. The categorized original stays available to the inbox owner. |
| False because the configured address differs | Hold locally and flag a routing configuration error. Never substitute a default destination. |
| Expression or connector failed | Inspect run history and reconcile delivery before retrying. |

Allow only a single approved mailbox, not an address list. A variable is not a security control: restrict who can edit the workflow and enforce permitted destinations through mail policy. For multiple teams, replace the single-reviewer comparison with an independently maintained allowlist per category. Recheck permissions for the original attachments, not just the category name.

[Return to the workflow](../../3.Runbook.md#step-4-6-route-only-unresolved-mail)
