---
name: 9router
description: 9Router AI gateway. Use when user mentions 9Router.
---

# 9Router

Local/remote AI gateway exposing OpenAI-compatible REST. One key, many providers, auto-fallback.

## Setup

```bash
export NINEROUTER_URL="http://localhost:20128"
export NINEROUTER_KEY="sk-..."
```

All requests: `${NINEROUTER_URL}/v1/...` with header `Authorization: Bearer ${NINEROUTER_KEY}`.

Verify: `curl $NINEROUTER_URL/api/health` → `{"ok":true}`

## Discover models

```bash
curl $NINEROUTER_URL/v1/models
curl $NINEROUTER_URL/v1/models/image
curl $NINEROUTER_URL/v1/models/tts
curl $NINEROUTER_URL/v1/models/web
curl $NINEROUTER_URL/v1/models/stt
curl $NINEROUTER_URL/v1/models/image-to-text
```

## Capability skills

- Chat → 9router-chat
- Image → 9router-image
- Web search → 9router-web-search
- Web fetch → 9router-web-fetch

## Errors

- 401 → refresh NINEROUTER_KEY
- 503 → wait or add providers