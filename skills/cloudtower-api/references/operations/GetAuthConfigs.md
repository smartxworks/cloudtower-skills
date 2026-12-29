# POST /get-auth-configs

**Resource:** [User](../resources/User.md)
**Operation ID:** `GetAuthConfigs`

## Parameters

| Name | In | Type | Required | Description |
|------|------|------|----------|-------------|
| `content-language` | header | ContentLanguage | No |  |
| `external-cloudtower-id` | header | string | No |  |

## Request Body

**Content Types:** `application/json`

**Schema:** [GetAuthConfigsParams](../schemas/Get/GetAuthConfigsParams.md)

## Responses

| Status | Description |
|--------|-------------|
| 200 |  |
| 400 | Bad request |
| 404 | Not found |
| 500 | Server error |

**Success Response Schema:**

Array of [AuthConfig](../schemas/Auth/AuthConfig.md)

