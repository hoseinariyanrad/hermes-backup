---
name: 9router-image
description: Image gen via 9Router /v1/images/generations.
---

# 9Router — Image Generation

Requires `NINEROUTER_URL` and optionally `NINEROUTER_KEY`.

## Discover

```bash
curl $NINEROUTER_URL/v1/models/image | jq '.data[].id'
```

## Endpoint

`POST $NINEROUTER_URL/v1/images/generations`

| Field | Required | Notes |
|---|---|---|
| `model` | yes | from /v1/models/image |
| `prompt` | yes | image description |
| `size` | no | 1024x1024, 1792x1024 |
| `response_format` | no | url / b64_json / binary |

## Save to file

```bash
curl -X POST "$NINEROUTER_URL/v1/images/generations?response_format=binary" \
  -H "Authorization: Bearer $NINEROUTER_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"gemini/gemini-3-pro-image-preview","prompt":"mountains","size":"1024x1024"}' \
  --output out.png
```