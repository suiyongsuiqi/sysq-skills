# SYSQ Task Workflows

## Choose the execution entry

- Prefer `sysq-mcp` for normal agent work.
- Use `sysq-cli` only if MCP is unavailable or the client cannot call MCP.
- Use `sysq-sdk` only when the user explicitly asks for integration code.
- If credentials are missing, explain that `SYSQ_BASE_URL` and `SYSQ_API_KEY` are required.

## Acquire a mailbox

MCP-first:

1. Read `sysq://mail/suffixes` or `sysq://mail/config` when suffix choice or pricing matters.
2. Call `sysq_mailbox_buy`, `sysq_mailbox_buy_random`, or `sysq_mailbox_buy_batch`.
3. Return the mailbox address, relevant ID, chosen suffix, and next step.

CLI fallback:

```bash
sysq --json mailbox buy --prefix demo --suffix gmail.com
sysq --json mailbox buy-random --suffix gmail.com --count 1
```

Use random purchase when the user does not care about the address shape. Use custom purchase when the prefix matters.

## Review unread mail

MCP-first:

1. Call `sysq_mail_unread_summary` to scope the mailbox set.
2. Call `sysq_mail_unread_list` to locate the relevant mailbox.
3. Call `sysq_mail_messages` for the target mailbox.
4. Use `afterId` or the incremental message resource when polling for fresh mail.
5. Extract OTP codes, verification links, reset links, deadlines, and suspicious messages.

CLI fallback:

```bash
sysq --json mail unread-summary
sysq --json mail unread-list
sysq --json mail messages --mailbox-id <id> --current 1 --size 20
sysq --json mail messages --mailbox-id <id> --current 1 --size 20 --after-id <afterId>
```

## Bind, mark read, and delete

Bind:

- MCP: `sysq_mailbox_bind`
- CLI: `sysq --json mailbox bind --target-user-id <id> --mailbox-id <id>`
- CLI alternative: `sysq --json mailbox bind --target-user-id <id> --full-address <address>`

Mark read:

- Only after explicit user request.
- MCP: `sysq_mail_mark_read`
- CLI: `sysq --json mail mark-read --mailbox-id <id> --message-id <id> --message-id <id>`

Delete:

- Treat as destructive and review targets first.
- MCP: `sysq_mailbox_remove` or `sysq_mailbox_remove_batch`
- CLI single: `sysq --json --yes mailbox remove <mailboxId>`
- CLI batch: `sysq --json --yes mailbox remove-batch [mailboxIds...] --file <path>`

## Use client prompts when supported

- Use `sysq_mailbox_triage` for one-mailbox triage.
- Use `sysq_buy_mailbox_for_task` when suffix selection or purchase reasoning matters.
- Use `sysq_cleanup_mailboxes` to review cleanup candidates before removal.

## Return compact results

- Acquisition: `fullAddress`, relevant ID, purchase method, suffix.
- Triage: mailbox, unread count, highest-priority messages.
- Extraction: sender, subject, code, link, timestamp, evidence.
- Cleanup: targeted mailboxes, action taken, result count.
