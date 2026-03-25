# SYSQ Capability Map

## Execution priority

- `sysq-mcp` is the default execution layer for agent mailbox work.
- `sysq-cli` is the fallback when MCP is unavailable.
- `sysq-sdk` is for explicit Node.js or TypeScript integration requests.

## MCP default layer

### Tools

- `sysq_mailbox_list`: list purchased mailboxes.
- `sysq_mailbox_buy`: buy one mailbox with a custom prefix.
- `sysq_mailbox_buy_random`: buy one or more random mailboxes.
- `sysq_mailbox_buy_batch`: buy multiple mailboxes in one request.
- `sysq_mailbox_bind`: bind a mailbox to another SYSQ user.
- `sysq_mailbox_remove`: remove one mailbox.
- `sysq_mailbox_remove_batch`: remove up to 20 mailboxes.
- `sysq_mail_unread_summary`: fetch unread counts across owned mailboxes.
- `sysq_mail_unread_list`: list owned mailboxes with unread mail.
- `sysq_mail_messages`: fetch mailbox messages, optionally with `afterId`.
- `sysq_mail_mark_read`: mark up to 100 messages as read.

### Resources

- `sysq://mail/config`: pricing and quota context.
- `sysq://mail/suffixes`: available mailbox suffixes.
- `sysq://mail/stats`: platform-level message and mailbox statistics.
- `sysq://user/mailboxes`: default owned mailbox listing.
- `sysq://user/mailboxes/{current}/{size}`: paged owned mailbox listing.
- `sysq://user/unread-mailboxes`: default unread mailbox listing.
- `sysq://user/unread-mailboxes/{current}/{size}`: paged unread mailbox listing.
- `sysq://mailbox/{mailBoxId}/messages/{current}/{size}`: paged mailbox messages.
- `sysq://mailbox/{mailBoxId}/messages/{current}/{size}/after/{afterId}`: incremental mailbox messages.

### Prompts

- `sysq_mailbox_triage`: guide one-mailbox triage.
- `sysq_buy_mailbox_for_task`: guide suffix review and purchase.
- `sysq_cleanup_mailboxes`: guide cleanup review before deletion.

### Environment

- `SYSQ_BASE_URL`
- `SYSQ_API_KEY`
- `sysq-mcp` is stdio-only in v1. Do not assume a streamable HTTP endpoint exists.

## CLI fallback

Use the CLI only if MCP tools are unavailable or the client cannot call MCP.

### Requirements

- `SYSQ_BASE_URL`
- `SYSQ_API_KEY`
- Add `--json` for machine-readable output.
- Add `--yes` only for destructive commands that the user explicitly requested.

### Command groups

- Mailboxes: `list`, `buy`, `buy-random`, `buy-batch`, `bind`, `remove`, `remove-batch`
- Mail: `unread-summary`, `unread-list`, `messages`, `mark-read`

### JSON contract

- Success shape: `ok`, `data`, `meta.command`
- Error shape: `ok`, `error.type`, `error.errorKey`, `error.message`

## SDK integration note

Use `sysq-sdk` only when the user wants SYSQ embedded in application code.

- Create the client with `createSysqSdk({ baseUrl, apiKey })`.
- Relevant mail methods: `purchaseMail`, `purchaseRandomMail`, `batchPurchaseMail`, `bindMailToAccount`, `fetchUserMailBoxes`, `fetchUserUnreadSummary`, `fetchUserUnreadMailBoxes`, `fetchMailList`, `markMessagesRead`, `removeUserMail`, `batchRemoveUserMail`.
- Keep SDK answers at the integration layer. Do not turn normal mailbox tasks into SDK tutorials.
