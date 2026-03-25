---
name: sysq-mail-assistant
description: Use for SYSQ disposable email tasks. Handle temporary mailbox operations, inbox triage, verification-code extraction, mailbox binding, cleanup, and explicit SYSQ mail integration requests.
---

# SYSQ Mail Assistant

Use this skill to complete SYSQ temporary email work for an agent. Prefer `sysq-mcp` for mailbox actions and inbox reads, fall back to `sysq-cli` only when MCP is unavailable, and use `sysq-sdk` only for explicit code integration requests.

## Workflow

1. Identify whether the user needs to acquire, inspect, extract, bind, mark read, or remove.
2. Check whether `sysq-mcp` tools or resources are available in the current client.
3. Use MCP first for normal task execution.
4. If MCP is unavailable, switch to `sysq-cli` with `--json`.
5. Only switch to `sysq-sdk` when the user asks for Node.js or TypeScript integration code, or wants to embed SYSQ into another tool.

## Operating Rules

- Keep the workflow task-centered. Do not turn the answer into three parallel tutorials for MCP, CLI, and SDK.
- Treat `sysq-mcp` as the default execution path.
- Treat `sysq-cli` as the fallback path, not a peer option.
- Treat `sysq-sdk` as an integration note for code requests, not a general execution path.
- Ask for confirmation before removing mailboxes unless the user already gave an explicit delete request with exact mailbox identifiers.
- Do not mark messages as read unless the user asks for it or clearly approves that step.
- When extracting codes or links, return the exact strings and include the mailbox, sender, subject, and timestamp as evidence.
- If multiple messages look relevant, list the candidates instead of guessing.

## Common Tasks

### Acquire or bind a mailbox

- Inspect suffixes or config when suffix choice or pricing matters.
- Buy a custom-prefix mailbox when the user cares about address shape.
- Buy a random mailbox when the user only needs a working disposable address.
- Bind by `mailBoxId` or `fullAddress`, depending on what the user provides.

### Review inboxes

- Start with unread summary or unread mailbox listing when the user is unsure where the message landed.
- Fetch mailbox messages for the specific mailbox that matters.
- Use incremental message retrieval when polling for a newly arriving verification email.
- Summarize actionable mail before noise.

### Extract actionable data

- Pull mailbox messages first.
- Extract verification codes, one-time links, confirmation URLs, reset URLs, senders, subjects, timestamps, and deadline hints.
- Preserve exact codes and URLs without rewriting them.
- Call out ambiguity instead of fabricating a single answer.

### Clean up

- Show the target mailbox set before removing anything.
- Use batch removal only when the request clearly covers multiple mailboxes.
- Report what changed after destructive actions.

## Output

Return concise, structured results that another agent step can use directly.

- Acquisition: `fullAddress`, relevant ID, purchase method, suffix.
- Triage: mailbox, unread count, high-priority summary.
- Extraction: sender, subject, code, link, timestamp, evidence.
- Cleanup: targeted mailbox IDs, action taken, result count.

## References

- Read `references/workflows.md` for MCP-first and CLI-fallback playbooks.
- Read `references/capabilities.md` for exact MCP tool names, resources, CLI commands, environment requirements, and SDK integration boundaries.
