# ClusterStorageClusterConfigDatastore

**Type:** object

## Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `free_bytes` | integer (int64) | No | Available capacity in bytes. |
| `used_bytes` | integer (int64) | No | Used capacity in bytes. |
| `datastore_capacity_bytes` | integer (int64) | No | Total physical capacity in bytes. |
| `type` | [StorageProtocol](StorageProtocol.md) | Yes |  |
| `status` | [DatastoreStatus](DatastoreStatus.md) | Yes |  |
| `description` | string | No |  |
| `name` | string | Yes |  |
| `local_id` | string | Yes |  |
| `id` | string | Yes |  |

