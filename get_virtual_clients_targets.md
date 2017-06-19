# (GET)/virtual_clients/targets

## Description

Gets back the applicable targets to create a VFC on based the type of location.

## Request

### Syntax

```
GET /api/virtual_clients/targets/?sid={sid}&type={type}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
type | type of location | string | required
- | VMware - create WIR on VMware targets |
- | Hyper-V - create WIR on Hyper-V targets |
os_id | OS ID of the client | long | optional; required only when 'type' is Hyper-V

### Response

200 success

#### Parameters

Returns an array of possible restore targets, with each target defined as follows:

Index | Value | Type | Returned
--- | --- | --- | ---
id | target id/uuid | string | always
name | target name | string | always
hyperv | array of information specific to Hyper-V targets | array | depends on application
vmware | array of information specific to vmware targets | array | depends on application

**For the Hyper-V information:**

Index | Value | Type | Returned
--- | --- | --- | ---
application | application name | string | always
datastores | array of datastore information | array of arrays | if available
- | name | datastore name | string
- | mb_size | datastore size | long
- | mb_free | free space on datastore | long
capabilities | array of host capabilities | array (object) | if available
- | is_cluster | the server is a Hyper-V cluster | boolean
- | supports_wir | supports Windows IR | boolean
- | supports_efi | supports EFI BIOS | boolean
- | supports_2tb_plus_drives | supports > 2TB disks | boolean

**For the VMware information:**

Index | Value | Type | Returned
--- | --- | --- | ---
parent_id | UUID of the vCenter to which ESX belongs | string | always
datastores | array of datastore information | array of arrays | always
- | name | datastore name | string
- | mb_size | datastore size | long
- | mb_free | free space on datastore | long
capabilities | array of host capabilities | array (object) | always
- | supports_wir | supports Windows IR | boolean
- | supports_efi | supports EFI BIOS | boolean
- | supports_2tb_plus_drives | supports vmdks > 2TB | boolean
- | supports_vmware_restore| supports VMware restore | boolean

### Example

```
GET /api/virtual_clients/targets/?sid=1&type=Hyper-V&os_id=35
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response

```

{
  "targets": [
    {
      "id": 7,
      "name": "HyperV2008R2",
      "application": "Hyper-V 2008 R2",
      "capabilities": {
        "is_cluster": false,
        "supports_wir": true,
        "supports_efi": false,
        "supports_2tb_plus_drives": false
      }
    },
    {
      "id": 8,
      "name": "UXHyper-V",
      "application": "Hyper-V 2008 R2",
      "datastores": [
        {
          "name": "C:\\\\",
          "mb_size": 2097151,
          "mb_free": 1969977
        },
        {
          "name": "D:\\\\",
          "mb_size": 2097151,
          "mb_free": 222292
        },
        {
          "name": "E:\\\\",
          "mb_size": 2097151,
          "mb_free": 637845
        },
        {
          "name": "F:\\\\",
          "mb_size": 2097051,
          "mb_free": 1539049
        }
      ],
      "capabilities": {
        "is_cluster": false,
        "supports_wir": true,
        "supports_efi": false,
        "supports_2tb_plus_drives": false
      }
    }
  ],
  "timestamp": 1437685326
}

```