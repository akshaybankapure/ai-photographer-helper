# AI Photographer Helper API

Base URL: `https://api.aiphotographer.example/v1`

Authenticate every request with a Bearer token:

```http
Authorization: Bearer <your_api_token>
```

## Endpoints

### Analyze a photo

`POST /analyze`

Upload or reference an image and receive quality scores, scene tags, and issue flags.

```bash
curl -X POST https://api.aiphotographer.example/v1/analyze \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "image_url": "https://cdn.example.com/shoots/portrait-01.jpg",
    "options": { "include_faces": true }
  }'
```

**Request body**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `image_url` | string (URI) | Yes | Image to analyze |
| `session_id` | string (UUID) | No | Session to group this analysis under |
| `options.include_faces` | boolean | No | Defaults to `true` |
| `options.include_histogram` | boolean | No | Defaults to `false` |

**Response (200)**

```json
{
  "id": "9f2c1a4e-7b8d-4c21-9a11-0e5f6d8a1b2c",
  "scores": {
    "overall": 82,
    "sharpness": 88,
    "exposure": 74,
    "composition": 80
  },
  "scene_tags": ["portrait", "outdoor", "golden-hour"],
  "issues": [
    {
      "code": "soft_focus_background",
      "message": "Subject is sharp; background blur is uneven on the left edge.",
      "severity": "info"
    }
  ]
}
```

`scores.overall` ranges from 0 to 100. `severity` is `info`, `warn`, or `error`.

### Composition suggestions

`POST /suggest/composition`

Returns framing, rule-of-thirds, leading-line, and crop recommendations.

**Request body** (shared with [lighting suggestions](#lighting-suggestions))

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `image_url` | string (URI) | Yes | Image to get suggestions for |
| `session_id` | string (UUID) | No | Session to group these suggestions under |
| `preset_id` | string | No | `id` of a preset from [`GET /presets`](#list-presets) |

```bash
curl -X POST https://api.aiphotographer.example/v1/suggest/composition \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "image_url": "https://cdn.example.com/shoots/portrait-01.jpg",
    "preset_id": "golden-hour-portrait"
  }'
```

**Response (200)**

```json
{
  "recommendations": [
    {
      "title": "Move the subject off center",
      "detail": "Place the eyes near the upper right rule-of-thirds intersection.",
      "confidence": 0.86
    }
  ],
  "suggested_crop": {
    "x": 0.08,
    "y": 0,
    "width": 0.8,
    "height": 1
  }
}
```

The values above are illustrative. The spec types `confidence` and the
`suggested_crop` fields as numbers but does not define their units or range.

### Lighting suggestions

`POST /suggest/lighting`

Recommends exposure, white-balance, and lighting setup changes. Takes the same
request body as [composition suggestions](#composition-suggestions).

```bash
curl -X POST https://api.aiphotographer.example/v1/suggest/lighting \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "image_url": "https://cdn.example.com/shoots/portrait-01.jpg" }'
```

**Response (200)**

```json
{
  "recommendations": [
    {
      "title": "Lift the shadows",
      "detail": "Add a reflector on the left to fill the shaded side of the face."
    }
  ],
  "exposure_delta_ev": 0.7,
  "white_balance_k": 5600
}
```

| Field | Type | Description |
|-------|------|-------------|
| `recommendations` | array | Each item has a `title` and `detail` |
| `exposure_delta_ev` | number | Exposure change in EV |
| `white_balance_k` | integer | White balance in kelvin |

### List presets

`GET /presets`

Returns creative presets.

| Query parameter | Type | Required | Description |
|-----------------|------|----------|-------------|
| `category` | string | No | `portrait`, `landscape`, `night`, `product`, `street`, or `all` |

```bash
curl "https://api.aiphotographer.example/v1/presets?category=portrait" \
  -H "Authorization: Bearer $TOKEN"
```

**Response (200)**

```json
{
  "presets": [
    {
      "id": "golden-hour-portrait",
      "name": "Golden hour portrait",
      "category": "portrait",
      "description": "Warm, low-angle light with a soft background."
    }
  ]
}
```

### Sessions

A session groups analyses and suggestions for a shoot.

| Method | Path | Description | Success |
|--------|------|-------------|---------|
| `POST` | `/sessions` | Create a shoot session | `201` with the session |
| `GET` | `/sessions` | List sessions | `200` with a page of sessions |
| `GET` | `/sessions/{sessionId}` | Get one session | `200` with the session |
| `DELETE` | `/sessions/{sessionId}` | Delete a session | `204` with no body |

`sessionId` is the UUID returned as `id` when the session is created.

#### Create a session

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | Up to 120 characters |
| `location` | string | No | Where the shoot takes place |
| `notes` | string | No | Free-form notes |

```bash
curl -X POST https://api.aiphotographer.example/v1/sessions \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Riverside engagement shoot",
    "location": "Pune",
    "notes": "Arrive one hour before sunset"
  }'
```

**Response (201)**

```json
{
  "id": "4b7d2f60-1c3e-4a58-8f9b-2d6c5e7a9013",
  "name": "Riverside engagement shoot",
  "location": "Pune",
  "notes": "Arrive one hour before sunset",
  "created_at": "2026-01-15T10:30:00Z",
  "analysis_count": 0
}
```

#### List sessions

| Query parameter | Type | Required | Description |
|-----------------|------|----------|-------------|
| `limit` | integer | No | Page size from 1 to 100, defaults to 20 |
| `cursor` | string | No | `next_cursor` value from the previous page |

```bash
curl "https://api.aiphotographer.example/v1/sessions?limit=20" \
  -H "Authorization: Bearer $TOKEN"
```

**Response (200)**

```json
{
  "data": [
    {
      "id": "4b7d2f60-1c3e-4a58-8f9b-2d6c5e7a9013",
      "name": "Riverside engagement shoot",
      "location": "Pune",
      "notes": "Arrive one hour before sunset",
      "created_at": "2026-01-15T10:30:00Z",
      "analysis_count": 12
    }
  ],
  "next_cursor": null
}
```

`next_cursor` can be `null`.

## Errors

All errors use a consistent envelope:

```json
{
  "error": {
    "code": "invalid_request",
    "message": "image_url is required",
    "request_id": "req_01HXYZ..."
  }
}
```

| Status | Meaning | Returned by |
|--------|---------|-------------|
| `400` | Invalid request body or parameters | All endpoints |
| `401` | Missing or invalid Bearer token | All endpoints |
| `404` | Resource not found | `GET` and `DELETE` on `/sessions/{sessionId}` |
| `413` | Image payload too large | `POST /analyze` |

## Spec

Machine-readable OpenAPI 3.0 definition: [`openapi.yaml`](./openapi.yaml)

Interactive HTML reference: [`api.html`](./api.html)
