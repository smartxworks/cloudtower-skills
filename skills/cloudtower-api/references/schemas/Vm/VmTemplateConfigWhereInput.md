# VmTemplateConfigWhereInput

**Type:** object

## Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `AND` | VmTemplateConfigWhereInput[] | No |  |
| `NOT` | VmTemplateConfigWhereInput[] | No |  |
| `OR` | VmTemplateConfigWhereInput[] | No |  |
| `architecture` | any | No |  |
| `architecture_in` | Architecture[] | No |  |
| `architecture_not` | any | No |  |
| `architecture_not_in` | Architecture[] | No |  |
| `clock_offset` | any | No |  |
| `clock_offset_in` | VmClockOffset[] | No |  |
| `clock_offset_not` | any | No |  |
| `clock_offset_not_in` | VmClockOffset[] | No |  |
| `cloud_init_supported` | boolean | No |  |
| `cloud_init_supported_not` | boolean | No |  |
| `content_library_vm_template` | any | No |  |
| `cpu_exclusive_expected_enabled` | boolean | No |  |
| `cpu_exclusive_expected_enabled_not` | boolean | No |  |
| `cpu_model` | string | No |  |
| `cpu_model_contains` | string | No |  |
| `cpu_model_ends_with` | string | No |  |
| `cpu_model_gt` | string | No |  |
| `cpu_model_gte` | string | No |  |
| `cpu_model_in` | string[] | No |  |
| `cpu_model_lt` | string | No |  |
| `cpu_model_lte` | string | No |  |
| `cpu_model_not` | string | No |  |
| `cpu_model_not_contains` | string | No |  |
| `cpu_model_not_ends_with` | string | No |  |
| `cpu_model_not_in` | string[] | No |  |
| `cpu_model_not_starts_with` | string | No |  |
| `cpu_model_starts_with` | string | No |  |
| `datastore` | any | No |  |
| `description` | string | No |  |
| `description_contains` | string | No |  |
| `description_ends_with` | string | No |  |
| `description_gt` | string | No |  |
| `description_gte` | string | No |  |
| `description_in` | string[] | No |  |
| `description_lt` | string | No |  |
| `description_lte` | string | No |  |
| `description_not` | string | No |  |
| `description_not_contains` | string | No |  |
| `description_not_ends_with` | string | No |  |
| `description_not_in` | string[] | No |  |
| `description_not_starts_with` | string | No |  |
| `description_starts_with` | string | No |  |
| `disks_every` | any | No |  |
| `disks_none` | any | No |  |
| `disks_some` | any | No |  |
| `entityAsyncStatus` | any | No |  |
| `entityAsyncStatus_in` | EntityAsyncStatus[] | No |  |
| `entityAsyncStatus_not` | any | No |  |
| `entityAsyncStatus_not_in` | EntityAsyncStatus[] | No |  |
| `firmware` | any | No |  |
| `firmware_in` | VmFirmware[] | No |  |
| `firmware_not` | any | No |  |
| `firmware_not_in` | VmFirmware[] | No |  |
| `guest_os_type` | any | No |  |
| `guest_os_type_in` | VmGuestsOperationSystem[] | No |  |
| `guest_os_type_not` | any | No |  |
| `guest_os_type_not_in` | VmGuestsOperationSystem[] | No |  |
| `ha` | boolean | No |  |
| `ha_not` | boolean | No |  |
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
| `io_policy` | any | No |  |
| `io_policy_in` | VmDiskIoPolicy[] | No |  |
| `io_policy_not` | any | No |  |
| `io_policy_not_in` | VmDiskIoPolicy[] | No |  |
| `local_id` | string | No |  |
| `local_id_contains` | string | No |  |
| `local_id_ends_with` | string | No |  |
| `local_id_gt` | string | No |  |
| `local_id_gte` | string | No |  |
| `local_id_in` | string[] | No |  |
| `local_id_lt` | string | No |  |
| `local_id_lte` | string | No |  |
| `local_id_not` | string | No |  |
| `local_id_not_contains` | string | No |  |
| `local_id_not_ends_with` | string | No |  |
| `local_id_not_in` | string[] | No |  |
| `local_id_not_starts_with` | string | No |  |
| `local_id_starts_with` | string | No |  |
| `machine_family` | string | No |  |
| `machine_family_contains` | string | No |  |
| `machine_family_ends_with` | string | No |  |
| `machine_family_gt` | string | No |  |
| `machine_family_gte` | string | No |  |
| `machine_family_in` | string[] | No |  |
| `machine_family_lt` | string | No |  |
| `machine_family_lte` | string | No |  |
| `machine_family_not` | string | No |  |
| `machine_family_not_contains` | string | No |  |
| `machine_family_not_ends_with` | string | No |  |
| `machine_family_not_in` | string[] | No |  |
| `machine_family_not_starts_with` | string | No |  |
| `machine_family_starts_with` | string | No |  |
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
| `memory` | number (double) | No |  |
| `memory_gt` | number (double) | No |  |
| `memory_gte` | number (double) | No |  |
| `memory_in` | number[] | No |  |
| `memory_lt` | number (double) | No |  |
| `memory_lte` | number (double) | No |  |
| `memory_not` | number (double) | No |  |
| `memory_not_in` | number[] | No |  |
| `name` | string | No |  |
| `name_contains` | string | No |  |
| `name_ends_with` | string | No |  |
| `name_gt` | string | No |  |
| `name_gte` | string | No |  |
| `name_in` | string[] | No |  |
| `name_lt` | string | No |  |
| `name_lte` | string | No |  |
| `name_not` | string | No |  |
| `name_not_contains` | string | No |  |
| `name_not_ends_with` | string | No |  |
| `name_not_in` | string[] | No |  |
| `name_not_starts_with` | string | No |  |
| `name_starts_with` | string | No |  |
| `nics_every` | any | No |  |
| `nics_none` | any | No |  |
| `nics_some` | any | No |  |
| `os` | string | No |  |
| `os_contains` | string | No |  |
| `os_ends_with` | string | No |  |
| `os_gt` | string | No |  |
| `os_gte` | string | No |  |
| `os_in` | string[] | No |  |
| `os_lt` | string | No |  |
| `os_lte` | string | No |  |
| `os_not` | string | No |  |
| `os_not_contains` | string | No |  |
| `os_not_ends_with` | string | No |  |
| `os_not_in` | string[] | No |  |
| `os_not_starts_with` | string | No |  |
| `os_starts_with` | string | No |  |
| `path` | string | No |  |
| `path_contains` | string | No |  |
| `path_ends_with` | string | No |  |
| `path_gt` | string | No |  |
| `path_gte` | string | No |  |
| `path_in` | string[] | No |  |
| `path_lt` | string | No |  |
| `path_lte` | string | No |  |
| `path_not` | string | No |  |
| `path_not_contains` | string | No |  |
| `path_not_ends_with` | string | No |  |
| `path_not_in` | string[] | No |  |
| `path_not_starts_with` | string | No |  |
| `path_starts_with` | string | No |  |
| `secure_boot_enabled` | boolean | No |  |
| `secure_boot_enabled_not` | boolean | No |  |
| `size` | number (double) | No |  |
| `size_gt` | number (double) | No |  |
| `size_gte` | number (double) | No |  |
| `size_in` | number[] | No |  |
| `size_lt` | number (double) | No |  |
| `size_lte` | number (double) | No |  |
| `size_not` | number (double) | No |  |
| `size_not_in` | number[] | No |  |
| `storage_cluster` | any | No |  |
| `sync_vm_time_on_resume` | boolean | No |  |
| `sync_vm_time_on_resume_not` | boolean | No |  |
| `type` | any | No |  |
| `type_in` | StorageClusterConfigStorageType[] | No |  |
| `type_not` | any | No |  |
| `type_not_in` | StorageClusterConfigStorageType[] | No |  |
| `vcfs_version` | string | No |  |
| `vcfs_version_contains` | string | No |  |
| `vcfs_version_ends_with` | string | No |  |
| `vcfs_version_gt` | string | No |  |
| `vcfs_version_gte` | string | No |  |
| `vcfs_version_in` | string[] | No |  |
| `vcfs_version_lt` | string | No |  |
| `vcfs_version_lte` | string | No |  |
| `vcfs_version_not` | string | No |  |
| `vcfs_version_not_contains` | string | No |  |
| `vcfs_version_not_ends_with` | string | No |  |
| `vcfs_version_not_in` | string[] | No |  |
| `vcfs_version_not_starts_with` | string | No |  |
| `vcfs_version_starts_with` | string | No |  |
| `vcpu` | integer (int32) | No |  |
| `vcpu_gt` | integer (int32) | No |  |
| `vcpu_gte` | integer (int32) | No |  |
| `vcpu_in` | integer[] | No |  |
| `vcpu_lt` | integer (int32) | No |  |
| `vcpu_lte` | integer (int32) | No |  |
| `vcpu_not` | integer (int32) | No |  |
| `vcpu_not_in` | integer[] | No |  |
| `video_type` | string | No |  |
| `video_type_contains` | string | No |  |
| `video_type_ends_with` | string | No |  |
| `video_type_gt` | string | No |  |
| `video_type_gte` | string | No |  |
| `video_type_in` | string[] | No |  |
| `video_type_lt` | string | No |  |
| `video_type_lte` | string | No |  |
| `video_type_not` | string | No |  |
| `video_type_not_contains` | string | No |  |
| `video_type_not_ends_with` | string | No |  |
| `video_type_not_in` | string[] | No |  |
| `video_type_not_starts_with` | string | No |  |
| `video_type_starts_with` | string | No |  |
| `vm_template` | any | No |  |
| `vm_version` | string | No |  |
| `vm_version_contains` | string | No |  |
| `vm_version_ends_with` | string | No |  |
| `vm_version_gt` | string | No |  |
| `vm_version_gte` | string | No |  |
| `vm_version_in` | string[] | No |  |
| `vm_version_lt` | string | No |  |
| `vm_version_lte` | string | No |  |
| `vm_version_not` | string | No |  |
| `vm_version_not_contains` | string | No |  |
| `vm_version_not_ends_with` | string | No |  |
| `vm_version_not_in` | string[] | No |  |
| `vm_version_not_starts_with` | string | No |  |
| `vm_version_starts_with` | string | No |  |
| `vtpm_enabled` | boolean | No |  |
| `vtpm_enabled_not` | boolean | No |  |
| `win_opt` | boolean | No |  |
| `win_opt_not` | boolean | No |  |

