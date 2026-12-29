# SyncReplicationPlan

**Type:** object

## Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `activation_timestamp` | string | No |  |
| `compression` | boolean | Yes |  |
| `createdAt` | string | Yes |  |
| `data_version` | integer (int32) | No |  |
| `delete_strategy` | any | No |  |
| `description` | string | No |  |
| `ec_k` | integer (int32) | No |  |
| `ec_m` | integer (int32) | No |  |
| `entityAsyncStatus` | any | No |  |
| `external_cloudtower` | any | No |  |
| `failover_test_ip_mapping` | NestedReplicationIPAddressMapping[] | No |  |
| `failover_test_keep_mac_address` | boolean | No |  |
| `failover_test_name_rule` | [ReplicaNameRule](ReplicaNameRule.md) | Yes |  |
| `failover_test_name_setting` | string | Yes |  |
| `failover_test_network_mapping` | NestedReplicationPlanNetworkMapping[] | No |  |
| `id` | string | Yes |  |
| `inbound` | boolean | No |  |
| `initialization_time_point` | string | No |  |
| `interval` | integer (int32) | No |  |
| `ip_mapping` | NestedReplicationIPAddressMapping[] | Yes |  |
| `keep_mac_address` | boolean | No |  |
| `keep_policy` | any | No |  |
| `keep_policy_value` | integer (int32) | No |  |
| `name` | string | Yes |  |
| `network_mapping` | NestedReplicationPlanNetworkMapping[] | Yes |  |
| `objects_descriptor` | NestedReplicationObjectDescriptor[] | Yes |  |
| `period` | any | No |  |
| `phase` | any | No |  |
| `replica_name_rule` | [ReplicaNameRule](ReplicaNameRule.md) | Yes |  |
| `replica_name_setting` | string | No |  |
| `replica_num` | integer (int32) | No |  |
| `replica_vms` | NestedReplicaVm[] | No |  |
| `replication_restore_points` | NestedReplicationRestorePoint[] | No |  |
| `resiliency_type` | any | No |  |
| `resource_version` | integer (int32) | No |  |
| `snapshot_consistent_type` | any | No |  |
| `status` | [BackupPlanStatus](BackupPlanStatus.md) | Yes |  |
| `storage_encrypted` | boolean | No |  |
| `storage_policy` | [VmVolumeElfStoragePolicyType](VmVolumeElfStoragePolicyType.md) | Yes |  |
| `target_cluster` | any | No |  |
| `target_cluster_descriptor` | [NestedReplicationClusterDescriptor](NestedReplicationClusterDescriptor.md) | Yes |  |
| `target_replication_service` | [NestedReplicationService](NestedReplicationService.md) | Yes |  |
| `thin_provision` | boolean | No |  |
| `time_points` | NestedBackupPlanTimePoint[] | No |  |
| `type` | [ReplicationPlanType](ReplicationPlanType.md) | Yes |  |
| `updatedAt` | string | Yes |  |
| `vms` | NestedVm[] | No |  |
| `weekdays` | WeekdayTypeEnum[] | No |  |

