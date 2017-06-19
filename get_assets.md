# (GET)/assets/?sid={sid}

## Description

Returns the list of assets that are protected, filterable by whether or not vms are included or not the asset is protected through a replicated backup (as on a target).

## Request

### Syntax

```
GET /api/assets/protected/?sid={sid}&include_vmware_client={0]1}&include_retention={0\1}&grandclient={0|1}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The following parameters may be added on the URL for additional filtering.

Name | Description | Type | Required
--- | --- | --- | ---
?sid={sid} | The system ID for the system for which we want to get assets | long | No
&grandclient | If true, return the assets created by replication (default: false) | boolean | No
&use_role_scope | If true, limit the scope of assets for the user by their role_scope if defined (default: false) | boolean | No

## Response

### Parameters

## Examples

### Sample Request

```
GET /api/assets/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```

{
    "data": [
        {
            "applications": {
                "1": {
                    "name": "file-level",
                    "type": "file-level",
                    "visible": true
                }
            },
            "asset_type": "physical",
            "credential_display": "None",
            "file_level_instance_id": 279,
            "gfs_policy": [],
            "grandclient": false,
            "id": 33,
            "ip": "192.168.40.222",
            "is_enabled": true,
            "is_encrypted": false,
            "is_hyperv_cluster": false,
            "is_synchable": false,
            "machine_type": "X86",
            "machine_type_id": 1,
            "min_max_policy": {
                "app_id": 1,
                "app_name": "file-level",
                "client_id": 33,
                "instance_id": 279,
                "legal_hold": 0,
                "name": "192.168.40.222",
                "retention_max": 0,
                "retention_min": 0
            },
            "name": "192.168.40.222",
            "os_family": "Linux",
            "os_type": "Linux",
            "os_type_id": 20,
            "priority": 300,
            "retention": "None",
            "supports_agent_push": false,
            "system_id": 1,
            "system_name": "myUEB11",
            "use_ssl": false,
            "version": "9.0.0-2.20150921_0204"
        },
        {
            "applications": {
                "1": {
                    "name": "file-level",
                    "type": "file-level",
                    "visible": true
                }
            },
            "asset_type": "physical",
            "credential_display": "aix-New-Credential",
            "credential_display": "aix-New-Credential",
            "credentials": {
                "credential_id": 56,
                "display_name": "aix-New-Credential",
                "is_default": false,
                "last_update": 0,
                "username": "root"
            },
            "file_level_instance_id": 294,
            "gfs_policy": [],
            "grandclient": false,
            "id": 46,
            "ip": "192.168.200.170",
            "is_enabled": true,
            "is_encrypted": false,
            "is_hyperv_cluster": false,
            "is_synchable": false,
            "machine_type": "RS",
            "machine_type_id": 64,
            "min_max_policy": {
                "app_id": 1,
                "app_name": "file-level",
                "client_id": 46,
                "instance_id": 294,
                "legal_hold": 0,
                "name": "aix",
                "retention_max": 0,
                "retention_min": 0
            },
            "name": "aix",
            "os_family": "AIX",
            "os_type": "AIX",
            "os_type_id": 16,
            "priority": 300,
            "retention": "None",
            "supports_agent_push": false,
            "system_id": 1,
            "system_name": "myUEB11",
            "use_ssl": false,
            "version": "6.3.0-1.20120629_10"
        },
        {
            "asset_type": "VMware Host",
            "children": [
                {
                    "asset_type": "VMware:VM",
                    "credential_display": "Admin",
                    "description": "VMware:VM",
                    "gfs_policy": [],
                    "id": 162,
                    "is_encrypted": false,
                    "min_max_policy": {
                        "app_id": 40,
                        "app_name": "VMware",
                        "client_id": 2,
                        "instance_id": 162,
                        "legal_hold": 0,
                        "name": "vCenter-lmc|2Small2Furious-2MB_restore",
                        "retention_max": 0,
                        "retention_min": 0
                    },
                    "name": "2Small2Furious-2MB_restore",
                    "parent_id": "510E309C-32F7-4C7F-899F-E3CCE07D33BC",
                    "retention": "None",
                    "system_id": 1,
                    "system_name": "myUEB11",
                    "version": "None"
                },
            ],
            "credential_display": "(Unnamed)",
            "id": "510E309C-32F7-4C7F-899F-E3CCE07D33BC",
            "ip": "10.101.208.189",
            "name": "vCenter-lmc",
            "system_id": 1,
            "system_name": "myUEB11",
            "username": "root"
        }
    ]
}




```