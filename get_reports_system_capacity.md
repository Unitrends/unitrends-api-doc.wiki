# (GET)/reports/system/capacity _or_ (GET)/reports/system_capacity

## Description

The report returns the total space, the available space used for one or more systems.  For each system, usage is given per client, vm, and application.

## Request

### Syntax

```
GET /api/reports/system/capacity/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

None.

### Response

200 success

#### Parameters

This API returns the system capacity down to the protected asset level for one or more systems.  Each system object returns the following data:

Index | Value | Type | Returned
--- | --- | --- | ---
system_id | id of system | int | always
system_name | name of system | string | always
used | amount of space used  in GB | float | always
available | amount of space used in GB | float | always
message | any message retarding the size used | string | always, may be empty
clients | array of information about clients (physical or virtual with an agent) |  array | always, may be empty
vms | array of information about vms | array | always, may be empty
<apps> | array of information about each app type | array | if app instances are present
 | e.g., Exchange, SQL, Oracle, NDMP Device, SharePoint, UCS Service Profile

The client information is defined as follows:

Index | Value | Type | Returned
--- | --- | --- | ---
name | protected asset name | string | always
last_full | size of last full backup in GB | float | always
num_fulls | the number of full backups | int | always

Each application object returns:

Index | Value | Type | Returned
--- | --- | --- | ---
name | item_name | string | always
last_full | size of last full backup in GB | float | always
num_fulls | the number of full backups | int | always


For the "Exchange" app:

* name is the database/storage group name.

For the "SQL Server" app:

* name is the database name, and another name is returned, _instance_name_.
* instance_name is the name of the SQL instance

For the "SharePoint" app:

* name is the Sharepoint instance name

For the "oracle" app:

* name is the Oracle sid name

For the "UCS Service Profile" app:

* name is the ucs name, e.g., "service profile"


The vm information is defined as follows:

Index | Value | Type | Returned
--- | --- | --- | ---
hypervisor | type of hypervisor, e.g., VMware, Hyper-V, Xen | string | always
host_name | name of hypervisor that hosts the vm | string | always
name | protected asset name | string | always
last_full | size of last full backup in GB | float | always
num_fulls | the number of full backups | int | if defined

### Example

#### Sample Request

```
GET /api/reports/system/capacity
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response


```
{
  "count": 11,
  "total": 11,
  "start": 1,
  "data": [
    {
      "system_id": 4,
      "system_name": "VMware_UEB",
      "used": 1.05957,
      "available": 128,
      "message": "",
      "clients": [
        {
          "name": "VMware_UEB",
          "last_full": 0,
          "num_fulls": 0,
          "apps": [
            
          ]
        },
        {
          "name": "AndrewUCS",
          "last_full": 0,
          "num_fulls": 0,
          "apps": [
            
          ]
        },
        {
          "name": "NetApp",
          "last_full": 0,
          "num_fulls": 0,
          "apps": [
            
          ]
        },
        {
          "name": "UX-Exchange2013",
          "last_full": 0.000977,
          "num_fulls": 2,
          "apps": [
            
          ]
        },
        {
          "name": "UX-HyperV-2008",
          "last_full": 0,
          "num_fulls": 0,
          "apps": [
            
          ]
        }
      ],
      "vms": [
        {
          "hypervisor": "Hyper-V",
          "host_name": "UX-HyperV-2008",
          "name": "Initial Store (AzMan Security Database for Hyper-V)",
          "last_full": 0.000977,
          "num_fulls": -1
        },
        {
          "hypervisor": "VMware",
          "host_name": "localhost.immed-sbs.local",
          "name": "AwakeOrAsleep?1MB",
          "last_full": 0.000977,
          "num_fulls": -1
        },
        {
          "hypervisor": "VMware",
          "host_name": "localhost.immed-sbs.local",
          "name": "DreamWithinADream-1MB",
          "last_full": 0.000977,
          "num_fulls": -1
        },
        {
          "hypervisor": "VMware",
          "host_name": "localhost.immed-sbs.local",
          "name": "IsTheTopSpinning_1MB",
          "last_full": 0.000977,
          "num_fulls": -1
        },
        {
          "hypervisor": "VMware",
          "host_name": "localhost.immed-sbs.local",
          "name": "WakingUp.1MB",
          "last_full": 0.000977,
          "num_fulls": -1
        }
      ]
    },
    {
      "system_id": 3,
      "system_name": "AndrewSource",
      "used": 212.703125,
      "available": 284,
      "message": "",
      "clients": [
        {
          "name": "fi-cluster",
          "last_full": 0,
          "num_fulls": 0,
          "apps": [
            
          ]
        }
      ],
      "vms": [ 

     ]
    }
  ],
  "timestamp": 1418249627
}


```