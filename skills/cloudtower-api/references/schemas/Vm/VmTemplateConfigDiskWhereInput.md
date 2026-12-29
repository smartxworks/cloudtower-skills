# VmTemplateConfigDiskWhereInput

**Type:** object

## Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `AND` | VmTemplateConfigDiskWhereInput[] | No |  |
| `NOT` | VmTemplateConfigDiskWhereInput[] | No |  |
| `OR` | VmTemplateConfigDiskWhereInput[] | No |  |
| `boot` | integer (int32) | No |  |
| `boot_gt` | integer (int32) | No |  |
| `boot_gte` | integer (int32) | No |  |
| `boot_in` | integer[] | No |  |
| `boot_lt` | integer (int32) | No |  |
| `boot_lte` | integer (int32) | No |  |
| `boot_not` | integer (int32) | No |  |
| `boot_not_in` | integer[] | No |  |
| `bus` | any | No |  |
| `bus_in` | Bus[] | No |  |
| `bus_not` | any | No |  |
| `bus_not_in` | Bus[] | No |  |
| `disabled` | boolean | No |  |
| `disabled_not` | boolean | No |  |
| `disk_name` | string | No |  |
| `disk_name_contains` | string | No |  |
| `disk_name_ends_with` | string | No |  |
| `disk_name_gt` | string | No |  |
| `disk_name_gte` | string | No |  |
| `disk_name_in` | string[] | No |  |
| `disk_name_lt` | string | No |  |
| `disk_name_lte` | string | No |  |
| `disk_name_not` | string | No |  |
| `disk_name_not_contains` | string | No |  |
| `disk_name_not_ends_with` | string | No |  |
| `disk_name_not_in` | string[] | No |  |
| `disk_name_not_starts_with` | string | No |  |
| `disk_name_starts_with` | string | No |  |
| `elf_storage_policy_ec_k` | integer (int32) | No |  |
| `elf_storage_policy_ec_k_gt` | integer (int32) | No |  |
| `elf_storage_policy_ec_k_gte` | integer (int32) | No |  |
| `elf_storage_policy_ec_k_in` | integer[] | No |  |
| `elf_storage_policy_ec_k_lt` | integer (int32) | No |  |
| `elf_storage_policy_ec_k_lte` | integer (int32) | No |  |
| `elf_storage_policy_ec_k_not` | integer (int32) | No |  |
| `elf_storage_policy_ec_k_not_in` | integer[] | No |  |
| `elf_storage_policy_ec_m` | integer (int32) | No |  |
| `elf_storage_policy_ec_m_gt` | integer (int32) | No |  |
| `elf_storage_policy_ec_m_gte` | integer (int32) | No |  |
| `elf_storage_policy_ec_m_in` | integer[] | No |  |
| `elf_storage_policy_ec_m_lt` | integer (int32) | No |  |
| `elf_storage_policy_ec_m_lte` | integer (int32) | No |  |
| `elf_storage_policy_ec_m_not` | integer (int32) | No |  |
| `elf_storage_policy_ec_m_not_in` | integer[] | No |  |
| `elf_storage_policy_replica_num` | integer (int32) | No |  |
| `elf_storage_policy_replica_num_gt` | integer (int32) | No |  |
| `elf_storage_policy_replica_num_gte` | integer (int32) | No |  |
| `elf_storage_policy_replica_num_in` | integer[] | No |  |
| `elf_storage_policy_replica_num_lt` | integer (int32) | No |  |
| `elf_storage_policy_replica_num_lte` | integer (int32) | No |  |
| `elf_storage_policy_replica_num_not` | integer (int32) | No |  |
| `elf_storage_policy_replica_num_not_in` | integer[] | No |  |
| `elf_storage_policy_stripe_num` | integer (int32) | No |  |
| `elf_storage_policy_stripe_num_gt` | integer (int32) | No |  |
| `elf_storage_policy_stripe_num_gte` | integer (int32) | No |  |
| `elf_storage_policy_stripe_num_in` | integer[] | No |  |
| `elf_storage_policy_stripe_num_lt` | integer (int32) | No |  |
| `elf_storage_policy_stripe_num_lte` | integer (int32) | No |  |
| `elf_storage_policy_stripe_num_not` | integer (int32) | No |  |
| `elf_storage_policy_stripe_num_not_in` | integer[] | No |  |
| `elf_storage_policy_thin_provision` | boolean | No |  |
| `elf_storage_policy_thin_provision_not` | boolean | No |  |
| `id` | string | No |  |
| `id_contains` | string | No |  |
| `id_ends_with` | string | No |  |
| `id_gt` | string | No |  |
| `id_gte` | string | No |  |
| `id_in` | string[] | No |  |
| `id_lt` | string | No |  |
| `id_lte` | string | No |  |
| `id_not` | string | No |  |
| `id_not_contains` | string | No |  |
| `id_not_ends_with` | string | No |  |
| `id_not_in` | string[] | No |  |
| `id_not_starts_with` | string | No |  |
| `id_starts_with` | string | No |  |
| `index` | integer (int32) | No |  |
| `index_gt` | integer (int32) | No |  |
| `index_gte` | integer (int32) | No |  |
| `index_in` | integer[] | No |  |
| `index_lt` | integer (int32) | No |  |
| `index_lte` | integer (int32) | No |  |
| `index_not` | integer (int32) | No |  |
| `index_not_in` | integer[] | No |  |
| `iscsi_lun` | any | No |  |
| `iscsi_lun_snapshot` | any | No |  |
| `max_bandwidth` | number (double) | No |  |
| `max_bandwidth_gt` | number (double) | No |  |
| `max_bandwidth_gte` | number (double) | No |  |
| `max_bandwidth_in` | number[] | No |  |
| `max_bandwidth_lt` | number (double) | No |  |
| `max_bandwidth_lte` | number (double) | No |  |
| `max_bandwidth_not` | number (double) | No |  |
| `max_bandwidth_not_in` | number[] | No |  |
| `max_bandwidth_policy` | any | No |  |
| `max_bandwidth_policy_in` | VmDiskIoRestrictType[] | No |  |
| `max_bandwidth_policy_not` | any | No |  |
| `max_bandwidth_policy_not_in` | VmDiskIoRestrictType[] | No |  |
| `max_iops` | integer (int32) | No |  |
| `max_iops_gt` | integer (int32) | No |  |
| `max_iops_gte` | integer (int32) | No |  |
| `max_iops_in` | integer[] | No |  |
| `max_iops_lt` | integer (int32) | No |  |
| `max_iops_lte` | integer (int32) | No |  |
| `max_iops_not` | integer (int32) | No |  |
| `max_iops_not_in` | integer[] | No |  |
| `max_iops_policy` | any | No |  |
| `max_iops_policy_in` | VmDiskIoRestrictType[] | No |  |
| `max_iops_policy_not` | any | No |  |
| `max_iops_policy_not_in` | VmDiskIoRestrictType[] | No |  |
| `provision_policy` | string | No |  |
| `provision_policy_contains` | string | No |  |
| `provision_policy_ends_with` | string | No |  |
| `provision_policy_gt` | string | No |  |
| `provision_policy_gte` | string | No |  |
| `provision_policy_in` | string[] | No |  |
| `provision_policy_lt` | string | No |  |
| `provision_policy_lte` | string | No |  |
| `provision_policy_not` | string | No |  |
| `provision_policy_not_contains` | string | No |  |
| `provision_policy_not_ends_with` | string | No |  |
| `provision_policy_not_in` | string[] | No |  |
| `provision_policy_not_starts_with` | string | No |  |
| `provision_policy_starts_with` | string | No |  |
| `resident_in_cache` | boolean | No |  |
| `resident_in_cache_not` | boolean | No |  |
| `size` | integer (int64) | No |  |
| `size_gt` | integer (int64) | No |  |
| `size_gte` | integer (int64) | No |  |
| `size_in` | integer[] | No |  |
| `size_lt` | integer (int64) | No |  |
| `size_lte` | integer (int64) | No |  |
| `size_not` | integer (int64) | No |  |
| `size_not_in` | integer[] | No |  |
| `storage_encrypted` | boolean | No |  |
| `storage_encrypted_not` | boolean | No |  |
| `storage_encryption_algorithm` | string | No |  |
| `storage_encryption_algorithm_contains` | string | No |  |
| `storage_encryption_algorithm_ends_with` | string | No |  |
| `storage_encryption_algorithm_gt` | string | No |  |
| `storage_encryption_algorithm_gte` | string | No |  |
| `storage_encryption_algorithm_in` | string[] | No |  |
| `storage_encryption_algorithm_lt` | string | No |  |
| `storage_encryption_algorithm_lte` | string | No |  |
| `storage_encryption_algorithm_not` | string | No |  |
| `storage_encryption_algorithm_not_contains` | string | No |  |
| `storage_encryption_algorithm_not_ends_with` | string | No |  |
| `storage_encryption_algorithm_not_in` | string[] | No |  |
| `storage_encryption_algorithm_not_starts_with` | string | No |  |
| `storage_encryption_algorithm_starts_with` | string | No |  |
| `storage_policy` | any | No |  |
| `storage_policy_in` | VmVolumeElfStoragePolicyType[] | No |  |
| `storage_policy_not` | any | No |  |
| `storage_policy_not_in` | VmVolumeElfStoragePolicyType[] | No |  |
| `type` | any | No |  |
| `type_in` | VmDiskType[] | No |  |
| `type_not` | any | No |  |
| `type_not_in` | VmDiskType[] | No |  |
| `vm_template_config` | any | No |  |
| `vm_volume_template_config_file` | any | No |  |
| `volume_storage_type` | any | No |  |
| `volume_storage_type_in` | VmTemplateConfigDiskVolumeStorageType[] | No |  |
| `volume_storage_type_not` | any | No |  |
| `volume_storage_type_not_in` | VmTemplateConfigDiskVolumeStorageType[] | No |  |

