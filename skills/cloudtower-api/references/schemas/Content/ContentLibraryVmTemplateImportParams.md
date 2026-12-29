# ContentLibraryVmTemplateImportParams

**Type:** object

## Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `vm_nics` | ContentLibraryImportVmNic[] | No |  |
| `disk_operate` | [ContentLibraryVmTemplateOvfDiskOperate](ContentLibraryVmTemplateOvfDiskOperate.md) | No |  |
| `ha` | boolean | No |  |
| `memory_unit` | [ByteUnit](ByteUnit.md) | No |  |
| `memory` | integer (int64) | No |  |
| `vcpu` | integer (int32) | No |  |
| `cpu_cores` | integer (int32) | No |  |
| `cpu_sockets` | integer (int32) | No |  |
| `description` | string | No |  |
| `name` | string | Yes |  |
| `upload_tasks` | string[] | Yes | Successful VMDK upload task IDs. For clustered-storage template imports,
upload to the explicit or inferred storage_config.storage_cluster_id;
otherwise upload to cluster_id. Use that target as cluster_id of /upload-elf-file. |
| `parsed_ovf` | [ParsedOVF](ParsedOVF.md) | Yes |  |
| `template_architecture` | [Architecture](Architecture.md) | No |  |
| `storage_config` | [StorageConfig](StorageConfig.md) | No |  |
| `cluster_id` | string | Yes |  |

