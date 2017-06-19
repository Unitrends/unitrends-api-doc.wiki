# (GET)/reports/replication/target_history _or_ (GET)/reports/replication_target_history

## Description

Returns a list of backups replicated to the local system (target) for the specified time range (or all days if not specified).  The local system must be a target.  As with all reports, data can be returned as JSON objects, or as a CSV or PDF file the user can download.

## Request

### Syntax

```
GET /api/reports/replication/target_history/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters are as described in the overall reports API, [here](get_reports).

## Response

200 success

### Parameters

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
source_system_name | name of system/appliance on which backup was replicated from  | string | always
joborder_name | name of joborder associated with this backup*** | string | always, empty string if not defined
- | *** - not in first-out | |
type | backup type, nicely formatted | string | always
 - | for Exchange,  e.g., "Full" instead of "Exchange Full" |
 - | for VMware, e.g., "Full" instead of "VMware Full" |
 - | for file-level, "Full" instead of "Master" |
replication_start_date| formatted replication start date and time | string | always
replication_end_date | formatted replication end date and time | string | always
replication_elapsed_time | Elapsed replication time, formatted as string | long | always
replication_status | Status of backup | string | always
 - | "Success" | |
 - | "Warning" | |
 - | "Failure" | |
 - | "Running" | |
replicated_size | Amount of data replicated in MB | long | always
files | Number of files backed up | long | for file types
encrypted | Indicates whether or backup is encrypted (true) or not | boolean | always
replication_status | Whether or not the backup has been replicated successfully, as string | always
 - | "N/A" | |
 - | "Needed" | |
 - | "Completed" | |
 - | "In Progress" | |
 - | "Waiting" | |
id | Backup id | long | optional

## Example

### Sample Request

```
GET /api/reports/replication/target_history
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response


```

{
  "count": 52,
  "total": 52,
  "start": 1,
  "data": [
    {
      "app_name": "VMware",
      "client_name": "vCenter-RRC",
      "database_name": "AwakeOrAsleep?1MB",
      "encrypted": false,
      "id": 534416,
      "instance_name": "localhost.immed-sbs.local",
      "replicated_size": 1,
      "replication_start_date": "Sep 9, 2015 11:50 pm",
      "replication_end_date": "Sep 9, 2015 11:51 pm",
      "replication_elapsed_time": "00:00:34",
      "replication_status": "Success",
      "source_system_name": "AndrewSource",
      "type": "Full"
    },
    {
      "app_name": "Xen",
      "client_name": "XenPoolMaster-181-113",
      "database_name": "SmallMeaningless1GB-AndrewVM",
      "encrypted": false,
      "id": 536696,
      "instance_name": "cb92d040-9a52-430e-a9d6-575643a2266f",
      "replicated_size": 1025,
      "replication_start_date": "Oct 1, 2015 3:21 am",
      "replication_end_date": "Oct 1, 2015 3:22 am",
      "replication_elapsed_time": "00:00:29",
      "replication_status": "Success",
      "source_system_name": "AndrewXenUEB2",
      "type": "Full"
    },
(shortened for an example)
    {
      "app_name": "VMware",
      "client_name": "vCenter-RRC",
      "database_name": "IsTheTopSpinning_1MB",
      "encrypted": false,
      "id": 537856,
      "instance_name": "localhost.immed-sbs.local",
      "replicated_size": 1,
      "replication_start_date": "Nov 9, 2015 6:04 pm",
      "replication_end_date": "Nov 9, 2015 6:04 pm",
      "replication_elapsed_time": "00:00:04",
      "replication_status": "Success",
      "source_system_name": "AndrewSource",
      "type": "Full"
    },
    {
      "app_name": "VMware",
      "client_name": "vCenter-RRC",
      "database_name": "IsTheTopSpinning_1MB",
      "encrypted": false,
      "id": 533958,
      "instance_name": "localhost.immed-sbs.local",
      "replicated_size": 1,
      "replication_start_date": "Sep 9, 2015 3:02 pm",
      "replication_end_date": "Sep 9, 2015 3:02 pm",
      "replication_elapsed_time": "00:00:00",
      "replication_status": "Failure",
      "source_system_name": "AndrewSource",
      "type": "Full"
    },
    {
      "app_name": "Xen",
      "client_name": "SanketAdding",
      "database_name": "SmallMeaningless1GB-AndrewVM",
      "encrypted": false,
      "files": 2,
      "id": 536923,
      "instance_name": "cb92d040-9a52-430e-a9d6-575643a2266f",
      "replicated_size": 1025,
      "replication_start_date": "Oct 14, 2015 5:02 pm",
      "replication_end_date": "Oct 14, 2015 5:03 pm",
      "replication_elapsed_time": "00:00:38",
      "replication_status": "Success",
      "source_system_name": "AndrewXenUEB4",
      "type": "Full"
    }
  ],
  "timestamp": 1447125384
}



```
