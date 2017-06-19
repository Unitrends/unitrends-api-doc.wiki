# (GET)/virtual_clients/snapshot_info

## Description

Gets back the information related to RDR snapshots that were created for the WIR client that was spun up on an external hypervisor. Currently only VMware is supported.

## Request

### Syntax

```
GET /api/virtual_clients/snapshot_info/?sid={sid}&type=VMware&guid={comma_separated_list_of_GUIDs}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
type | Hypervisor location where the virtual client was spun up | string | required
- | VMware - create WIR on VMware targets |
guid | GUID/s of the WIR client/s retrieved when the list of virtual clients is initially returned. For more than one clients, this should be comma-separated | string | required

### Response

200 success

#### Parameters

"snapshots" is a sub-array for each VM

Index | Value | Type | Returned
--- | --- | --- | ---
vms | Complete array containing all the information for each of the virtual client |array | always
vm_guid | Returned for each VM to distinguish between VMs | string | always
vm_name | Returned for each VM | string | -
snapshots | array of snapshot information specific to that VM | array | -
snapshot_name | Name of the snapshot | string | Currently not useful | -
identifier | Identifier for the snapshot to be returned on the PUT/POST call | string | always
backup_date | Date and time of the Backup from which the snapshot was created | string | always
error | Returned for a VM if the WIR client was not found at all | string | -

### Example

The GUIDs are of the virtual clients that are spun up on VMware
```
GET /api/virtual_clients/targets/?sid=1&type=VMware&uuid=4203473c-fc4e-c1ed-4cb8-931197551d14,42035f8d-ffec-7946-17e8-6ef6d77d0ab8,654
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response

Example return value:

```
#!python

{
  "vms": [
    {
      "vm_guid": "4203473c-fc4e-c1ed-4cb8-931197551d14",
      "vm_name": "Unitrends_win7-64--fakeIP",
      "snapshots": [
        {
          "snapshot_name": "unitrends_RDR",
          "identifier": "snapshot-24663",
          "backup_date": "05/05/2016 02:45:02 am"
        },
        {
          "snapshot_name": "Unitrends_Rdr",
          "identifier": "snapshot-24664",
          "backup_date": "05/10/2016 02:39:02 pm"
        },
        {
          "snapshot_name": "Unitrends_Rdr",
          "identifier": "snapshot-24661",
          "backup_date": "05/01/2016 12:35:02 pm"
        }
      ]
    },
    {
      "vm_guid": "42035f8d-ffec-7946-17e8-6ef6d77d0ab8",
      "vm_name": "Unitrends_w2k8r2--InvalidIP",
      "snapshots": []
    },
    {
      "vm_guid": "654",
      "error": "VMware connection information for this virtual machine was not found in the Database."
    }
  ],
  "timestamp": 1464288412
}
```
