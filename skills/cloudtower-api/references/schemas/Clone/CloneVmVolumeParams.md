# CloneVmVolumeParams

**Type:** object

## Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `where` | [VmVolumeWhereUniqueInput](VmVolumeWhereUniqueInput.md) | Yes |  |
| `data` | object | Yes |  |

## Nested Fields

### `data`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `provision_policy` | [VmVolumeProvisionPolicy](VmVolumeProvisionPolicy.md) | No |  |
| `description` | string | No |  |
| `name` | string | Yes |  |

