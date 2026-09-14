---
name: 9router-web-fetch
description: Fetch URL to markdown via 9Router /v1/web/fetch.
---

# 9Router — Web Fetch

Requires `NINEROUTER_URL` and optionally `NINEROUTER_KEY`.

## Discover

```bash
curl $NINEROUTER_URL/v1/models/web | jq '.data[] | select(.kind=="webFetch") | .id'
```

## Endpoint

`POST $NINEROUTER_URL/v1/web/fetch`

| Field | Required | Notes |
|---|---|---|
| `model` | yes | e.g. firecrawl, jina-reader, tavily |
| `url` | yes | URL to extract |
| `format` | no | markdown / text / html |
| `max_characters` | no | truncate output |

## Example

```bash
curl -X POST $NINEROUTER_URL/v1/web/fetch \
  -H "Authorization: Bearer ***" \
  -H "Content-Type: application/json" \
  -d '{"model":"jina-reader","url":"https://example.com","format":"markdown"}'
```