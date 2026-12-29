# ContentLibraryVmTemplateCreationParams

**Type:** object

## Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `storage_configs` | ContentLibraryVmTemplateStoragePlacement[] | No | Template file placements. Provide nonempty storage_configs or clusters. |
| `clusters` | [ClusterWhereInput](ClusterWhereInput.md) | No |  |
| `cloud_init_supported` | boolean | No |  |
| `vm` | [VmWhereUniqueInput](VmWhereUniqueInput.md) | Yes |  |
| `description` | string | No |  |
| `name` | string | Yes |  |

