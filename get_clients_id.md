# (GET)/clients/{id}

## Description

Get the client with the specified id.

## Request

### Syntax

```
GET api/clients/{id}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Required
--- | --- | :---:
client_id| The client ID for the client for which we want to get information | Yes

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


####type-ids
Type IDs supported are:


OS Type | ID | | OS Type | ID
------ | -------: | ---------- | ----- | -------:
 DOS | 1 | | Win 16 | 2
 NT | 3 | | Windows 95 | 4
 OS/2 | 5 | | Novell | 6
 unix3 | 7 | | ODT | 8
 OS5 | 9 | | unix4 | 10
 Solaris | 11 | | SunOS | 12
 Novell 4 | 13 | | OSF1 | 14
 NT Server | 15 | |  AIX | 16
 SGI | 17 | | DGUX | 18
 HP/ux | 19 | | linux | 20
 bsdi | 21 | | USL | 22
 Unixware | 23 | | FreeBSD | 24
 MacOS | 25 | | Novell | 26
 Novell 6 | 27 | | Novell 65 | 28
 Windows 2000 | 29 | | Windows XP | 30
 Windows 2003 | 31 | | Windows Vista | 32
 IBMI5 | 33 | | OES | 34
 Windows 2008 | 35 | | Win 2008 R2 | 36
 Windows 7 | 37 | | Windows 8 | 38
 Windows 2012 | 39 | | Generic | 40
 Windows 8.1 | 41 | | Windows 2012 R2 | 42

## Examples

### Sample Request

```
GET api/clients/34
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
    }
]
```
