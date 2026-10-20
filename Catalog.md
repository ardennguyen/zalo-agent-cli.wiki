# Catalog / Shop (`catalog`)

> Requires a **zBusiness Pro** account (business profile, Business badge, product catalogs, storefront page).

> [!NOTE]
> Catalogs count against a Zalo-side cap. If `catalog create` fails with `Lỗi không xác định`, you are probably at the limit — run `catalog list` and delete an unused one first.

## Catalogs

| Command | Description |
|---------|-------------|
| `catalog list [-l limit] [-p page]` | List catalogs |
| `catalog create <name>` | Create catalog |
| `catalog rename <catalogId> <name>` | Rename |
| `catalog delete <catalogId>` | Delete |

## Products

| Command | Description |
|---------|-------------|
| `catalog products <catalogId> [-l limit] [-p page]` | List products |
| `catalog add-product <catalogId> <name> <price> <desc> [--photos urls...]` | Add product |
| `catalog update-product <catalogId> <productId> <name> <price> <desc> [--photos urls...]` | Update |
| `catalog delete-product <catalogId> <productIds...>` | Delete |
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
