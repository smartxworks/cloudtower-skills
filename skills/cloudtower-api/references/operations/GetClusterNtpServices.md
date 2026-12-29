# POST /get-cluster-ntp-services

**Resource:** [Cluster](../resources/Cluster.md)
**Operation ID:** `GetClusterNtpServices`

## Parameters

| Name | In | Type | Required | Description |
|------|------|------|----------|-------------|
| `external-cloudtower-id` | header | string | No |  |

## Request Body

**Required:** Yes

**Content Types:** `application/json`

**Schema:** [GetClusterNtpServicesRequestBody](../schemas/Get/GetClusterNtpServicesRequestBody.md)

## Responses

| Status | Description |
|--------|-------------|
| 200 |  |
| 400 | Bad request |
| 404 | Not found |
| 500 | Server error |

**Success Response Schema:**

Array of [ClusterNtpServicesInfo](../schemas/Cluster/ClusterNtpServicesInfo.md)

## Security

- **Authorization**
