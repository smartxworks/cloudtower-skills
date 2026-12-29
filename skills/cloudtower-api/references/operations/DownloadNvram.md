# POST /download_nvram

**Resource:** [Vm](../resources/Vm.md)
**Operation ID:** `DownloadNvram`

## Parameters

| Name | In | Type | Required | Description |
|------|------|------|----------|-------------|
| `content-language` | header | ContentLanguage | No |  |
| `external-cloudtower-id` | header | string | No |  |

## Request Body

**Required:** Yes

**Content Types:** `application/json`

**Schema:** [NvramParams](../schemas/Nvram/NvramParams.md)

## Responses

| Status | Description |
|--------|-------------|
| 200 |  |
| 400 | Bad request |
| 404 | Not found |
| 500 | Server error |

**Success Response Schema:**

[NvramDownloadResponse](../schemas/Nvram/NvramDownloadResponse.md)

## Security

- **Authorization**
