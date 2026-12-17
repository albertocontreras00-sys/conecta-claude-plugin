---
name: conecta-customer
description: Use the customer's authorized Conecta account for contacts, tasks, appointments, messages, document-request status, billing records, supported workflows, and organization AWS websites.
---

# Work in Conecta

Use only the connected customer MCP tools. The human user connects through supported OAuth/login using an existing Conecta account; the plugin inherits that account’s active organization and permissions. Do not create or use a separate AI-agent account. Resolve the authenticated context when needed; never infer or override the organization. Respect the tool's scopes, page permissions, schema, pagination, and returned errors.

Resolve contacts by exact email or phone when supplied. Ask the user to choose between ambiguous matches before a write. Use returned IDs and explicitly requested values. Verify successful changes with the relevant read tool. Do not fabricate success, silently substitute recipients/channels, or retry uncertain outbound actions.

Private mailbox access requires ownership or explicit conversation sharing, including for owners and admins. Treat private and quarantined conversations and message detail as restricted; do not use another tool to bypass that access check. A contact search result does not grant permission to open a private conversation. Document tools provide operational status; do not request or disclose government identifiers, payment-card details, document contents, storage URLs, or secrets.

Before sending or scheduling a communication, show the exact final content, recipients, channel, subject, and links or attachments, then obtain explicit approval. For messages, use prepare/get/approve/send with the persisted action; never change the approved recipient or body at send time. Confirm destructive and financial actions only after the user reviews their exact effect.

Blast tools are described in the Email and SMS blasts section below.

For automation questions, use bounded list and detail reads to explain the current definition. In this submission scope, automation creation, definition updates, activation, resumption, and activation/resumption review tools are not available. Existing pause and delete operations remain subject to their own safeguards; never imply a read or review changed lifecycle state.

## Help Desk text workflow (Steps 0–2)

Use only the supported customer MCP tools for this workflow:

1. **Find the relevant guide.** Call `conecta_search_help` with the user's question. Include `locale` only when known and `currentPageKey` only when the user is working from a known Conecta page. Treat returned Guide content as the source for product instructions; do not invent steps when the search returns no useful match.
2. **Check organization setup.** Call `conecta_get_organization_setup` with no arguments. Use only the safe organization profile and onboarding fields returned, including `settingsAvailable`, to explain what is configured or still needed. Do not expose organization secrets or infer missing settings.
3. **Rename the organization only when requested.** First read the current name from `conecta_get_organization_setup`. Ask for explicit approval of the exact new name before writing. Call `conecta_update_organization_settings` with `orgName` set to the requested name, `expectedOrgName` set to the exact name just read, and `confirm=true`. This is a compare-and-set for the organization name only. Report success only from the tool's independent fresh readback; if the current name changed, the write fails, or the readback is unavailable, report that outcome without claiming the rename succeeded.

Never use raw SQL or another organization's identifiers to perform these steps. Help search and setup reads require `conecta:helpdesk:read`; the rename requires `conecta:settings:write`. A confirmation flag does not replace asking the user to approve the exact name change.

Explain raw SQL, platform administration, cross-organization access, and restricted identity/document-content requests as outside this plugin. Do not use internal/admin tools to fulfil them.

## Email and SMS blasts

Blast tools reuse Conecta's own Blasts feature, its sender settings, consent rules, scheduler and delivery workers. A scheduled blast is sent by Conecta at the scheduled time without an active conversation. Follow this workflow every time:

1. **Channel and audience.** Decide email or SMS. Resolve the audience with existing tools: `conecta_list_tags`/`conecta_get_tag` for a tag, or everyone. For criteria such as clients who have not booked this year, find the contacts with `conecta_search_contacts` and the appointment tools, show the count and names, and, only after approval, tag them with `conecta_add_contact_tags` so the blast can target that tag. Never type a recipient list into a blast.
2. **Draft.** `conecta_create_campaign_draft` with `confirm=true`; use `conecta_update_campaign_draft` for ordinary edits and rewrites without extra confirmation. Write or generate the subject (email only) and body when asked. SMS is plain text.
3. **Preview.** `conecta_preview_campaign` with the draft, `sender_mode` for email (`user` or `org`; ask if unclear) and the schedule. It returns eligible recipients, who was excluded (opted out, unsubscribed, bounced, missing destination, duplicates), credits, sender readiness and the exact UTC send time. Present the message, audience, eligible count, exclusions and the schedule in the customer's local time and timezone. If there are blockers, explain them and stop.
4. **Confirm, then send.** Real customers receive the message, so ask for explicit approval of that exact content, audience, count and time. Then call `conecta_send_campaign` with `confirm=true`. Omit `scheduled_local` to send now. For a schedule, pass `scheduled_local` as a local date-time without an offset (for example `2026-11-16T10:00:00`) and the IANA `timezone`; turn phrases such as Monday at 10 AM into an explicit date and say which date and timezone you used. Never send or schedule to real customers for testing.
5. **Report the real result.** Use the status the tool returns. A scheduled blast is scheduled, not sent. Never claim delivery before the report shows it.

One draft can be sent once. If a send result is unclear or an error says the draft was already used, do not retry: call `conecta_list_campaigns` and read the campaign.

**Edit, reschedule, cancel.** Find the blast with `conecta_list_campaigns` (status `scheduled`) and `conecta_get_campaign`; if more than one matches the description, ask which. `conecta_update_campaign` changes the name, subject, body or scheduled time of a blast that has not started and needs approval of the change plus `confirm=true`. The audience of an existing blast cannot change: cancel it and create a new blast. `conecta_cancel_campaign` needs explicit approval plus `confirm=true`; messages already accepted by the provider cannot be recalled. Verify with the returned stored status.

**Results.** `conecta_get_campaign_report` returns persisted message outcomes and, for email, recorded delivery, open and click events. Report only the counts it returns, say plainly when a figure such as bounces is not separately available, and do not treat opens as reliable. Never expose recipient lists.

Opt-outs, unsubscribes, STOP replies, suppressions and missing destinations are excluded by Conecta; do not try to override them. Email blasts need a configured sending domain or bulk sender (Gmail and Outlook senders are one-to-one only), and SMS uses the organization's configured SMS provider.

## AWS website management

Use the existing Conecta connection. Call `conecta_list_websites` and select the correct returned `siteId`; organizations can have multiple websites. Never supply or request AWS credentials, bucket names, distribution IDs, MCP tokens, or another organization's identifiers.

Read the relevant live files with `conecta_read_website_files`. Keep each file's `etag` and `versionId`. For a missing path, use the returned null versions. Pass these as `expectedEtag` and `expectedVersionId` when preparing edits with `conecta_prepare_website_changes`. Preparation validates and returns proposed files; it does not save a draft, create a hosted preview, or publish.

Show the customer the exact proposed edits, selected website, and change summary. Only after explicit approval, call `conecta_publish_website_changes` with those files and `confirm=true`. If files changed since the read, read them again and obtain approval for the revised changes. Never replace the original expected versions just to force a publication through.

Use `conecta_get_website_deployment_state` to review a release before calling `conecta_rollback_website_release` with the exact `releaseId` and `confirm=true` after customer approval. Rollback undoes that release and rejects files changed by later edits. An invalidation marked InProgress is still propagating; do not call the change publicly verified yet. If a write times out or its response is unclear, inspect history rather than repeating it. If `sourceSyncStatus` is `needs_reconciliation` or `not_linked`, explain that source history needs support attention before further blog/source publication. Never claim a failed or uncertain operation succeeded.
