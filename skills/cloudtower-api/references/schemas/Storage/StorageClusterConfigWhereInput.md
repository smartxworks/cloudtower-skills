# StorageClusterConfigWhereInput

**Type:** object

## Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `AND` | StorageClusterConfigWhereInput[] | No |  |
| `NOT` | StorageClusterConfigWhereInput[] | No |  |
| `OR` | StorageClusterConfigWhereInput[] | No |  |
| `compute_cluster` | any | No |  |
| `connect_state` | any | No |  |
| `connect_state_in` | StorageClusterConnectState[] | No |  |
| `connect_state_not` | any | No |  |
| `connect_state_not_in` | StorageClusterConnectState[] | No |  |
| `created_time` | string | No |  |
| `created_time_gt` | string | No |  |
| `created_time_gte` | string | No |  |
| `created_time_in` | string[] | No |  |
| `created_time_lt` | string | No |  |
| `created_time_lte` | string | No |  |
| `created_time_not` | string | No |  |
| `created_time_not_in` | string[] | No |  |
| `datastore` | any | No |  |
| `default_storage_encryption` | boolean | No |  |
| `default_storage_encryption_algorithm` | string | No |  |
| `default_storage_encryption_algorithm_contains` | string | No |  |
| `default_storage_encryption_algorithm_ends_with` | string | No |  |
| `default_storage_encryption_algorithm_gt` | string | No |  |
| `default_storage_encryption_algorithm_gte` | string | No |  |
| `default_storage_encryption_algorithm_in` | string[] | No |  |
| `default_storage_encryption_algorithm_lt` | string | No |  |
| `default_storage_encryption_algorithm_lte` | string | No |  |
| `default_storage_encryption_algorithm_not` | string | No |  |
| `default_storage_encryption_algorithm_not_contains` | string | No |  |
| `default_storage_encryption_algorithm_not_ends_with` | string | No |  |
| `default_storage_encryption_algorithm_not_in` | string[] | No |  |
| `default_storage_encryption_algorithm_not_starts_with` | string | No |  |
| `default_storage_encryption_algorithm_starts_with` | string | No |  |
| `default_storage_encryption_not` | boolean | No |  |
| `default_storage_policy` | any | No |  |
| `default_storage_policy_ec_k` | integer (int32) | No |  |
| `default_storage_policy_ec_k_gt` | integer (int32) | No |  |
| `default_storage_policy_ec_k_gte` | integer (int32) | No |  |
| `default_storage_policy_ec_k_in` | integer[] | No |  |
| `default_storage_policy_ec_k_lt` | integer (int32) | No |  |
| `default_storage_policy_ec_k_lte` | integer (int32) | No |  |
| `default_storage_policy_ec_k_not` | integer (int32) | No |  |
| `default_storage_policy_ec_k_not_in` | integer[] | No |  |
| `default_storage_policy_ec_m` | integer (int32) | No |  |
| `default_storage_policy_ec_m_gt` | integer (int32) | No |  |
| `default_storage_policy_ec_m_gte` | integer (int32) | No |  |
| `default_storage_policy_ec_m_in` | integer[] | No |  |
| `default_storage_policy_ec_m_lt` | integer (int32) | No |  |
| `default_storage_policy_ec_m_lte` | integer (int32) | No |  |
| `default_storage_policy_ec_m_not` | integer (int32) | No |  |
| `default_storage_policy_ec_m_not_in` | integer[] | No |  |
| `default_storage_policy_in` | VmVolumeElfStoragePolicyType[] | No |  |
| `default_storage_policy_not` | any | No |  |
| `default_storage_policy_not_in` | VmVolumeElfStoragePolicyType[] | No |  |
| `default_storage_policy_replica_num` | integer (int32) | No |  |
| `default_storage_policy_replica_num_gt` | integer (int32) | No |  |
| `default_storage_policy_replica_num_gte` | integer (int32) | No |  |
| `default_storage_policy_replica_num_in` | integer[] | No |  |
| `default_storage_policy_replica_num_lt` | integer (int32) | No |  |
| `default_storage_policy_replica_num_lte` | integer (int32) | No |  |
| `default_storage_policy_replica_num_not` | integer (int32) | No |  |
| `default_storage_policy_replica_num_not_in` | integer[] | No |  |
| `default_storage_policy_stripe_num` | integer (int32) | No |  |
| `default_storage_policy_stripe_num_gt` | integer (int32) | No |  |
| `default_storage_policy_stripe_num_gte` | integer (int32) | No |  |
| `default_storage_policy_stripe_num_in` | integer[] | No |  |
| `default_storage_policy_stripe_num_lt` | integer (int32) | No |  |
| `default_storage_policy_stripe_num_lte` | integer (int32) | No |  |
| `default_storage_policy_stripe_num_not` | integer (int32) | No |  |
| `default_storage_policy_stripe_num_not_in` | integer[] | No |  |
| `default_storage_policy_thin_provision` | boolean | No |  |
| `default_storage_policy_thin_provision_not` | boolean | No |  |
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
| `error_state` | any | No |  |
| `error_state_in` | StorageClusterErrorState[] | No |  |
| `error_state_not` | any | No |  |
| `error_state_not_in` | StorageClusterErrorState[] | No |  |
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
| `iscsi_port` | string | No |  |
| `iscsi_port_contains` | string | No |  |
| `iscsi_port_ends_with` | string | No |  |
| `iscsi_port_gt` | string | No |  |
| `iscsi_port_gte` | string | No |  |
| `iscsi_port_in` | string[] | No |  |
| `iscsi_port_lt` | string | No |  |
| `iscsi_port_lte` | string | No |  |
| `iscsi_port_not` | string | No |  |
| `iscsi_port_not_contains` | string | No |  |
| `iscsi_port_not_ends_with` | string | No |  |
| `iscsi_port_not_in` | string[] | No |  |
| `iscsi_port_not_starts_with` | string | No |  |
| `iscsi_port_starts_with` | string | No |  |
| `iscsi_vip` | string | No |  |
| `iscsi_vip_contains` | string | No |  |
| `iscsi_vip_ends_with` | string | No |  |
| `iscsi_vip_gt` | string | No |  |
| `iscsi_vip_gte` | string | No |  |
| `iscsi_vip_in` | string[] | No |  |
| `iscsi_vip_lt` | string | No |  |
| `iscsi_vip_lte` | string | No |  |
| `iscsi_vip_not` | string | No |  |
| `iscsi_vip_not_contains` | string | No |  |
| `iscsi_vip_not_ends_with` | string | No |  |
| `iscsi_vip_not_in` | string[] | No |  |
| `iscsi_vip_not_starts_with` | string | No |  |
| `iscsi_vip_starts_with` | string | No |  |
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
| `storage_cluster` | any | No |  |
| `storage_cluster_uuid` | string | No |  |
| `storage_cluster_uuid_contains` | string | No |  |
| `storage_cluster_uuid_ends_with` | string | No |  |
| `storage_cluster_uuid_gt` | string | No |  |
| `storage_cluster_uuid_gte` | string | No |  |
| `storage_cluster_uuid_in` | string[] | No |  |
| `storage_cluster_uuid_lt` | string | No |  |
| `storage_cluster_uuid_lte` | string | No |  |
| `storage_cluster_uuid_not` | string | No |  |
| `storage_cluster_uuid_not_contains` | string | No |  |
| `storage_cluster_uuid_not_ends_with` | string | No |  |
| `storage_cluster_uuid_not_in` | string[] | No |  |
| `storage_cluster_uuid_not_starts_with` | string | No |  |
| `storage_cluster_uuid_starts_with` | string | No |  |
| `type` | any | No |  |
| `type_in` | StorageClusterConfigStorageType[] | No |  |
| `type_not` | any | No |  |
| `type_not_in` | StorageClusterConfigStorageType[] | No |  |
| `username` | string | No |  |
| `username_contains` | string | No |  |
| `username_ends_with` | string | No |  |
| `username_gt` | string | No |  |
| `username_gte` | string | No |  |
| `username_in` | string[] | No |  |
| `username_lt` | string | No |  |
| `username_lte` | string | No |  |
| `username_not` | string | No |  |
| `username_not_contains` | string | No |  |
| `username_not_ends_with` | string | No |  |
| `username_not_in` | string[] | No |  |
| `username_not_starts_with` | string | No |  |
| `username_starts_with` | string | No |  |

