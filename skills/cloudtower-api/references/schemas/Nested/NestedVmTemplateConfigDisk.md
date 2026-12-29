# NestedVmTemplateConfigDisk

**Type:** object

## Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `boot` | integer (int32) | Yes |  |
| `bus` | [Bus](Bus.md) | Yes |  |
| `disk_name` | string | No |  |
| `id` | string | Yes |  |
| `index` | integer (int32) | Yes |  |
| `size` | integer (int64) | No |  |
| `type` | [VmDiskType](VmDiskType.md) | Yes |  |
| `vm_volume_template_config_file` | any | No |  |
| `volume_storage_type` | [VmTemplateConfigDiskVolumeStorageType](VmTemplateConfigDiskVolumeStorageType.md) | Yes |  |

