# Friends (`friend`)

> **From an AI agent:** the MCP tool `zalo_friend` covers friend status, sent and received requests, send / accept / reject / cancel, and the friend list. See [MCP Server](MCP-Server). Everything else on this page is CLI-only.

| Command | Description |
|---------|-------------|
| `friend list` | List all friends |
| `friend search <name>` | Search friends by display name, Zalo name or the alias you gave them (get thread_id) |
| `friend online` | List online friends |
| `friend find <query>` | Find by phone or ID |
| `friend info <userId>` | Get user profile |
| `friend add <userId> [-m msg]` | Send friend request |
| `friend accept <userId>` | Accept request |
| `friend remove <userId>` | Remove friend |
| `friend block <userId>` | Block user |
| `friend unblock <userId>` | Unblock user |
| `friend last-online <userId>` | Check last seen |
| `friend find-username <username>` | Find by Zalo username |
| `friend alias <friendId> <alias>` | Set nickname |
| `friend alias-list [-c count] [-p page]` | List all aliases |
| `friend alias-remove <friendId>` | Remove alias |
| `friend reject <userId>` | Reject friend request |
| `friend undo-request <userId>` | Cancel sent request |
| `friend sent-requests` | List sent requests |
| `friend request-status <userId>` | Check request status |
| `friend close` | List close friends |
| `friend recommendations` | Friend recommendations & received requests |
| `friend find-phones <phones...>` | Find users by phone numbers |
| `friend qr <userIds...>` | QR code image URL of one or more users; Zalo answers for your own id, and returned nothing for a friend when measured |
| `friend common-groups <friendIds...>` | Groups you share with each friend |
| `friend biz <friendId>` | A user's business account details (category, address, website, email) |
| `friend block-feed <userId> [--unblock]` | Hide a user's posts from your feed; `--unblock` shows them again |

## Examples

```bash
# Find someone by phone
zalo-agent friend find 0901234567

# Set a nickname
zalo-agent friend alias <friendId> "Boss"

# Check who sent you requests
zalo-agent friend recommendations
```
