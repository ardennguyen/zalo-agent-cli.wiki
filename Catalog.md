# Catalog / Shop (`catalog`)

> Needs Zalo Shop turned on for the account (`catalog register on`). An account with no zBusiness package then has its default catalog for products; a **zBusiness** package (zBusiness Basic included) sets how many catalogs and products it may create, and adds the business profile, Business badge and storefront page. `account status` shows the package and its limits.

**11 commands.** `catalog delete` and `delete-product` ask first (`--yes`, `--dry-run`). From an AI agent: the MCP tool `zalo_catalog` (engine 3.0.0). `account status` shows the account's zBusiness package and its limits.

> [!NOTE]
> Catalogs count against a Zalo-side cap. If `catalog create` fails with `Lỗi không xác định`, you are probably at the limit — run `catalog list` and delete an unused one first.

## Catalogs

| Command | Description |
|---------|-------------|
| `catalog list [-l limit] [-p page]` | List catalogs: every page unless `-l` or `-p` asks for one |
| `catalog create <name>` | Create a catalog; its name takes at most 36 characters (engine 4.4.0) |
| `catalog rename <catalogId> <name>` | Rename; its cover picture stays (engine 4.3.0) |
| `catalog delete <catalogId> [-y, --yes] [--dry-run]` | Delete; acts only with `--yes` ([confirmation guard](Home#confirmation-before-destructive-actions), engine 3.0.0) |

## Products

| Command | Description |
|---------|-------------|
| `catalog products <catalogId> [-l limit] [-p page]` | List products: every page unless `-l` or `-p` asks for one |
| `catalog product <productId>` | Show one product (engine 3.0.0) |
| `catalog add-product <catalogId> <name> <price> <desc> [--photos urls...]` | Add product (up to 5 photos; more is refused before any upload, engine 3.0.0). At most 120 characters for the name, 12 digits for the price, 3,000 characters for the description (engine 4.4.0) |
| `catalog update-product <catalogId> <productId> [name] [price] [desc] [--name text] [--price text] [--description text] [--photos urls...\|--no-photos]` | Change what you give, as an argument or a flag; the product is read first and the rest stays, its photos too (engine 4.3.0). `--photos` sets its photos (up to 5), `--no-photos` takes them away |
| `catalog delete-product <catalogId> <productIds...> [-y, --yes] [--dry-run]` | Delete; acts only with `--yes` (engine 3.0.0) |
| `catalog upload-photo <filePath>` | Upload photo (returns URL) |

```bash
# Upload photo first, then create product
zalo-agent catalog upload-photo product.jpg --json
# use returned URL with --photos
zalo-agent catalog add-product <catalogId> "Lọc dầu" "50000" "Lọc dầu chính hãng" --photos <url>
```

## Feature switch

| Command | Description |
|---------|-------------|
| `catalog register <on\|off>` | Turn the Zalo Shop catalog feature on or off for this account |

An empty `catalog list` or `catalog products` answer gives empty lists with `--json` (engine 3.0.0). A catalog changed on another device reaches `listen --events catalog` as `catalog_changed`.
