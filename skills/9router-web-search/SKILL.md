---
name: 9router-web-search
description: Web search via 9Router /v1/search.
---

# 9Router — Web Search

Requires `NINEROUTER_URL` and optionally `NINEROUTER_KEY`.

## Discover

```bash
curl $NINEROUTER_URL/v1/models/web | jq '.data[] | select(.kind=="webSearch") | .id'
```

## Endpoint

`POST $NINEROUTER_URL/v1/search`

| Field | Required | Notes |
|---|---|---|
| `model` | yes | e.g. tavily, brave, exa |
| `query` | yes | search query |
| `max_results` | no | default 5 |

## Example

```bash
curl -X POST $NINEROUTER_URL/v1/search \
  -H "Authorization: Bearer ***" \
  -H "Content-Type: application/json" \
  -d '{"model":"tavily","query":"open source","max_results":5}'
```

## Response

```json
{"results":[{"title":"...","url":"https://...","snippet":"..."}]}
```