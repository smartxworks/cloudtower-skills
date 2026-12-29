# POST /get-labels

**Resource:** [Label](../resources/Label.md)
**Operation ID:** `GetLabels`

## Parameters

| Name | In | Type | Required | Description |
|------|------|------|----------|-------------|
| `content-language` | header | ContentLanguage | No |  |
| `x-skip-resources` | header | string | No |  |
| `external-cloudtower-id` | header | string | No |  |

## Request Body

**Required:** Yes

**Content Types:** `application/json`

**Schema:** [GetLabelsRequestBody](../schemas/Get/GetLabelsRequestBody.md)

## Responses

| Status | Description |
|--------|-------------|
| 200 |  |
| 400 | Bad request |
| 404 | Not found |
| 500 | Server error |

**Success Response Schema:**

Array of [Label](../schemas/Label/Label.md)

## Security

- **Authorization**
