# (GET)/reports/replication/capacity_or_ (GET)/reports/replication_capacity

## Description

Returns the logical size of the space used on a target by each of its replicating sources.  This will be larger than the physical space used as storage on an appliance is deduplicated.  The return value is broken down by each protected asset (instance) that is replicating from a given source.  If no system id is specified, capacity for all replicating sources is returned, otherwise, capacity for a single system is returned.

## Request

### Syntax

```
GET /api/reports/replication/capacity/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters are as described in the overall reports API, [here](get_reports).

### Response

200 success

#### Parameters

For JSON object returns, the report items are returned in a _data_ array.  For support of paging, the following properties are used:

* start - indicates where the report data is starting
* count - indicates the number of records returned
* total - indicates the total number of records in the result set

The _data_ array properties are as follows:

Index | Value | Type | Returned
--- | --- | --- | ---
client_name | name of client  | string | always
app_name | application name | string | always
instance_name | Name of instance or server name | string | always, empty string if not defined
database_name | Name of database, storage group, or VM | string | always, empty string if not defined
system_name | name of system/appliance on which backup is associated  | string | always
size | size of the replicated backups in MB | int | always
retention_policy | name of retention policy used | string | always ***
retention_id | id of retention policy used | int | always ***


*** Retention policy information may not be available in Release 1.

### Example

#### Sample Request

```
GET /api/reports/replication/capacity
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response


```

{
  "count": 8,
  "total": 8,
  "start": 1,
  "data": [
    {
      "app_name": "file-level",
      "client_name": "devpc601",
      "instance_name": "",
      "database_name": "",
      "size": 1,
      "system_name": "AndrewSource"
    },
    {
      "app_name": "VMware",
      "client_name": "localhost.immed-sbs.local",
      "instance_name": "WakingUp.1MB",
      "database_name": "",
      "size": 1,
      "system_name": "AndrewSource"
    },
    {
      "app_name": "VMware",
      "client_name": "localhost.immed-sbs.local",
      "instance_name": "IsTheTopSpinning_1MB",
      "database_name": "",
      "size": 1,
      "system_name": "AndrewSource"
    },
    {
      "app_name": "Hyper-V 2008 R2",
      "client_name": "HVSVR2008R2",
      "instance_name": "Initial Store (AzMan Security Database for Hyper-V)",
      "database_name": "",
      "size": 1,
      "system_name": "AndrewSource"
    },
    {
      "app_name": "VMware",
      "client_name": "localhost.immed-sbs.local",
      "instance_name": "DreamWithinADream-1MB",
      "database_name": "",
      "size": 6,
      "system_name": "VMware_UEB"
    },
    {
      "app_name": "VMware",
      "client_name": "localhost.immed-sbs.local",
      "instance_name": "IsTheTopSpinning_1MB",
      "database_name": "",
      "size": 6,
      "system_name": "VMware_UEB"
    },
    {
      "app_name": "VMware",
      "client_name": "localhost.immed-sbs.local",
      "instance_name": "WakingUp.1MB",
      "database_name": "",
      "size": 6,
      "system_name": "VMware_UEB"
    },
    {
      "app_name": "VMware",
      "client_name": "localhost.immed-sbs.local",
      "instance_name": "AwakeOrAsleep?1MB",
      "database_name": "",
      "size": 4,
      "system_name": "VMware_UEB"
    }
  ],
  "timestamp": 1418056883
}



```
