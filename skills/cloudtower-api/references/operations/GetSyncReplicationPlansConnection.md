# POST /get-sync-replication-plans-connection

**Resource:** [SyncReplicationPlan](../resources/SyncReplicationPlan.md)
**Operation ID:** `GetSyncReplicationPlansConnection`

## Parameters

| Name | In | Type | Required | Description |
|------|------|------|----------|-------------|
| `content-language` | header | ContentLanguage | No |  |
| `external-cloudtower-id` | header | string | No |  |

## Request Body

**Required:** Yes

**Content Types:** `application/json`

**Schema:** [GetSyncReplicationPlansConnectionRequestBody](../schemas/Get/GetSyncReplicationPlansConnectionRequestBody.md)

## Responses

| Status | Description |
|--------|-------------|
| 200 |  |
| 400 | Bad request |
| 404 | Not found |
| 500 | Server error |

**Success Response Schema:**

[SyncReplicationPlanConnection](../schemas/Sync/SyncReplicationPlanConnection.md)

## Security

- **Authorization**
