# (GET)/inventory

## Description

Get the inventory for the specified system, or the children of a specified inventory node.

## Request

### Syntax

```
GET /api/inventory/rdr
GET /api/inventory/rdr/?sid={sid}

Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Response

200 success

#### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
id | node ID | int | always
name | node name | string | always
nodes | direct children of this node | array or null if no children | always
guest_os | OS of the VM | string | optional for Hyperv VMs


### Examples

#### Sample Request

```
GET /api/inventory/rdr
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response

GET /inventory/?sid=1

```
{
    "inventory": [
        {
            "type_family": 1000,
            "id": 7,
            "name": "UEB187",
            "type": 1001,
            "nodes": [
                {
                    "type_family": 1001,
                    "id": "7_backups",
                    "name": "Backups",
                    "type": 1002,
                    "nodes": [
                        {
                            "type_family": 202000,
                            "id": "7_5_40_49434d53-0200-909a-2500-9a902500e3ce_77",
                            "name": "Unitrends_Exchange2016",
                            "type": 202009,
                            "nodes": [],
                            "guest_os": "Microsoft Windows Server 2012 (64-bit)"
                        },
                        {
                            "type_family": 202000,
                            "id": "7_5_40_49434d53-0200-909a-2500-9a902500e3ce_78",
                            "name": "DiskExclusionTest",
                            "type": 202009,
                            "nodes": [],
                            "guest_os": "Other 2.6.x Linux (64-bit)"
                        }
                    ]
                },
                {
                    "type_family": 1001,
                    "id": "7_wir",
                    "name": "Windows IR",
                    "type": 1002,
                    "nodes": [
                        {
                            "type_family": 202000,
                            "id": "7_virtual_40_1",
                            "name": "Unitrends_SP2007",
                            "type": 202012,
                            "nodes": [],
                            "guest_os": "windows"
                        }
                    ]
                }
            ]
        },
        {
            "type_family": 1000,
            "id": 1,
            "name": "UEB_Mahesh_RDR",
            "type": 1001,
            "nodes": [
                {
                    "type_family": 1001,
                    "id": "1_backups",
                    "name": "Backups",
                    "type": 1002,
                    "nodes": [
                        {
                            "type_family": 202000,
                            "id": "1_2_40_49434d53-0200-909a-2500-9a902500e3ce_29",
                            "name": "Mahesh's-VMFromScript",
                            "type": 202009,
                            "nodes": [],
                            "guest_os": "Microsoft Windows Server 2003 (64-bit)"
                        },
                        {
                            "type_family": 202000,
                            "id": "1_2_40_49434d53-0200-909a-2500-9a902500e3ce_21",
                            "name": "Small_Meaningless_VM_restore_restore_restore_restore",
                            "type": 202009,
                            "nodes": [],
                            "guest_os": "Red Hat Enterprise Linux 6 (64-bit)"
                        },
                        {
                            "type_family": 201000,
                            "id": "1_3_50_55",
                            "name": "Initial Store (AzMan Security Database for Hyper-V)",
                            "type": 201003,
                            "nodes": []
                        },
                        {
                            "type_family": 201000,
                            "id": "1_3_50_53",
                            "name": "Small_Meaningless_VM",
                            "type": 201003,
                            "nodes": []
                        }
                    ]
                },
                {
                    "type_family": 1001,
                    "id": "1_backupcopies",
                    "name": "Backup Copies",
                    "type": 1002,
                    "nodes": [
                        {
                            "type_family": 1000,
                            "id": "1_backupcopies_2",
                            "name": "UEB186",
                            "type": 1001,
                            "nodes": [
                                {
                                    "type_family": 202000,
                                    "id": "2_8_40_49434d53-0200-909a-2500-9a902500e3ce_98",
                                    "name": "IsTheTopSpinning_1MB_restore_restore",
                                    "type": 202009,
                                    "nodes": [],
                                    "guest_os": "Red Hat Enterprise Linux 6 (64-bit)"
                                }
                            ]
                        }
                    ]
                },
                {
                    "type_family": 1001,
                    "id": "1_wir",
                    "name": "Windows IR",
                    "type": 1002,
                    "nodes": [
                        {
                            "type_family": 201000,
                            "id": "1_virtual_50_2",
                            "name": "Unitrends_HyperV1",
                            "type": 201007,
                            "nodes": [],
                            "guest_os": "windows"
                        },
                        {
                            "type_family": 202000,
                            "id": "1_virtual_40_1",
                            "name": "Unitrends_win7",
                            "type": 202012,
                            "nodes": [],
                            "guest_os": "windows"
                        }
                    ]
                }
            ]
        }
    ],
    "timestamp": 1465473523
}

```
