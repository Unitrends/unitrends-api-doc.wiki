# (GET)/clients/target-list/?sid={sid}

## Description

Returns the list of Windows clients on the target.

## Related Resources

[(GET)/clients](get_clients)

## Request

### Syntax

```
GET /api/clients/target-list/??sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | :---:
?sid={sid} | The system ID for the system for which we want to get clients| long | No


## Response

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
id | client id | long | always
name | client name | string | always
priority | priority | long | always
is_enabled | Indicates whether client is enabled | boolean | always
is_synchable | Indicates whether client is synchable | boolean | always
is_encrypted | Indicates whether client is encrypted | boolean | always
use_ssl | Indicates whether client uses SSL to communicate to the appliance or not (only displayed by RRC if master.ini setting UseSSL in Configuration Options is "Yes" or "yes") | boolean | always
machine_type_id | Machine type id | long | always
machine_type | Machine type string | string | always
os_type_id | Operating system type id, [list here](#type-ids) | long | always
os_type | Operating system type string | string | always
version | Agent version installed on the client, e.g., "4.2.0", or "unknown" if the version is not available. | string | always
applications | Client application information, defines any of the Unitrends-protected applications installed on the client | array | always (empty if no applications)
virtual_id | The id of the virtual client used for Windows failover virtualization. | long | if applicable (virtual client configured)
is_hyperv_cluster | Indicates whether or not the client is a Windows Hyper-V cluster server. | boolean | always
credentials | Server information/credentials information as defined in Table 3.  This information is used to connect to the client for management operations, e.g., push install/upgrade of an agent on the system. | array | always (empty if no information)
grandclient | Indicator if this client is directly attached (false) or a grand-client (true) | boolean | always
generic_property | Generic OS property for clients: | long | always
  | | 0 for Cisco UCS Manager | |
asset_type | type of asset associated with the client | string | always
- | physical | The asset is a physical client
supports_agent_push | the client OS type supports agent push | boolean | always

## Examples

### Sample Request

```
GET api/clients/target-list
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```
[
    {
        "id": 34,
        "name": "RRC_AD",
        "priority": 300,
        "is_enabled": true,
        "is_synchable": false,
        "is_encrypted": false,
        "is_hyperv_cluster": false,
        "grandclient": false,
        "use_ssl": false,
        "machine_type": "X64",
        "machine_type_id": 264,
        "os_type": "Windows 2008 R2",
        "os_type_id": 36,
        "version": "7.3.0-0",
        "asset-type": "physical",
        "applications": {
            "1": {
                "name": "file-level",
                "type": "file-level",
                "visible": true
            },
            "21": {
                "name": "SQL Server 2005",
                "type": "SQL Server",
                "visible": true
            },
            "50": {
                "name": "Hyper-V 2008 R2",
                "type": "Hyper-V",
                "visible": true
            }
        }
    },
    {
        "id": 40,
        "name": "UX25",
        "priority": 300,
        "is_enabled": true,
        "is_synchable": false,
        "is_encrypted": false,
        "is_hyperv_cluster": false,
        "grandclient": false,
        "use_ssl": false,
        "machine_type": "X64",
        "machine_type_id": 264,
        "os_type": "Windows 2008 R2",
        "os_type_id": 36,
        "asset-type": "physical",
        "version": "7.1.0-0",
        "applications": {
            "1": {
                "name": "file-level",
                "type": "file-level",
                "visible": true
            },
            "21": {
                "name": "SQL Server 2005",
                "type": "SQL Server",
                "visible": true
            },
            "50": {
                "name": "Hyper-V 2008 R2",
                "type": "Hyper-V",
                "visible": true
            }
        }
    },
    {
        "id": 41,
        "name": "UX32",
        "priority": 300,
        "is_enabled": true,
        "is_synchable": false,
        "is_encrypted": false,
        "is_hyperv_cluster": false,
        "grandclient": false,
        "use_ssl": false,
        "machine_type": "X64",
        "machine_type_id": 264,
        "os_type": "Windows 2003",
        "os_type_id": 31,
        "asset-type": "VMware:VM",
        "version": "7.4.0-0",
        "applications": {
            "1": {
                "name": "file-level",
                "type": "file-level",
                "visible": true
            }
        }
    },
    {
        "id": 57,
        "name": "UX20",
        "priority": 300,
        "is_enabled": true,
        "is_synchable": false,
        "is_encrypted": false,
        "is_hyperv_cluster": false,
        "grandclient": false,
        "use_ssl": false,
        "machine_type": "X64",
        "machine_type_id": 264,
        "os_type": "Windows 2008 R2",
        "os_type_id": 36,
        "asset-type": "physical",
        "version": "6.3.0",
        "applications": {
            "1": {
                "name": "file-level",
                "type": "file-level",
                "visible": true
            },
            "50": {
                "name": "Hyper-V 2008 R2",
                "type": "Hyper-V",
                "visible": true
            }
        }
    }
]
```