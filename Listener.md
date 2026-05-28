# Listener (`listen`)

Real-time message listener with webhook and local storage.

```bash
# Basic listen
zalo-agent listen

# DM only + webhook
zalo-agent listen -f user -w https://your-n8n.com/webhook/zalo

# Save messages locally as JSONL
zalo-agent listen --save ./zalo-logs

# JSON mode + save + webhook
zalo-agent --json listen --save ./zalo-logs -w https://webhook.url

# Auto-accept friend requests
zalo-agent listen --auto-accept
```

## Flags

| Flag | Description |
|------|-------------|
| `-e <events>` | Event types: message, friend, group, reaction |
| `-f <filter>` | Filter: user, group, all |
| `-w <url>` | Webhook URL |
| `--save <dir>` | Save JSONL locally |
| `--no-self` | Exclude own messages |
| `--auto-accept` | Auto-accept friend requests |

## JSONL Storage

One file per thread (`<threadId>.jsonl`), each line is a JSON object with event data + `savedAt` timestamp.

Useful as workaround for chat history — Zalo API only returns ~20 recent messages.
