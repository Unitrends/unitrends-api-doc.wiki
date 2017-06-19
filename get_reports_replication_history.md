# (GET)/reports/replication/history _or_ (GET)/reports/replication_history

## Description

Returns a list of replicated backups for the specified time range (or all days if not specified).  This is a combination of both the [(GET)/reports/replication/source_history](get_reports_replication_source_history) and the [(GET)/reports/replication/target_history](get_reports_replication_target_history).  As with all reports, data can be returned as JSON objects, or as a CSV or PDF file the user can download.

## Request

### Syntax

```
GET /api/reports/replication/history/?sid={sid}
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
* show_source_report - indicates whether or not the source_data array is returned
* show_target_report - indicates whether or not the target_data array is returned

The _source_data_ array properties are as follows:

Index | Value | Type | Returned
--- | --- | --- | ---
client_name | name of client  | string | always
app_name | application name | string | always
instance_name | Name of instance or server name | string | always, empty string if not defined
database_name | Name of database, storage group, or VM | string | always, empty string if not defined
system_name | name of system/appliance on which backup is associated  | string | always
joborder_name | name of joborder associated with this backup*** | string | always, empty string if not defined
- | *** - not in first-out | |
type | backup type, nicely formatted | string | always
 - | for Exchange,  e.g., "Full" instead of "Exchange Full" |
 - | for VMware, e.g., "Full" instead of "VMware Full" |
 - | for file-level, "Full" instead of "Master" |
start_date| formatted backup start date and time | string | always
end_date | formatted backup end date and time  | string | always
start_date| formatted replication start date and time | string | always
end_date | formatted replication end date and time | string | always
elapsed_time | Elapsed backup time formatted as string | string | always
replication_elapsed_time | Elapsed replication time, formatted as string | long | always
status | Status of backup | string | always
 - | "Success" | |
 - | "Warning" | |
 - | "Failure" | |
 - | "Running" | |
size | Size of backup in MB | long | always
replicated_size | Amount of data replicated in MB | long | always
files | Number of files backed up | long | for file types
encrypted | Indicates whether or backup is encrypted (true) or not | boolean | always
replication_status | Whether or not the backup has been replicated successfully, as string | always
 - | "N/A" | |
 - | "Needed" | |
 - | "Completed" | |
 - | "In Progress" | |
 - | "Waiting" | |


Optional fields are:

Index | Value | Type | Returned
--- | --- | --- | ---
id | Backup id | long | optional
verify_status | Whether or not the backup has been verified successfully, as defined by this string | string | always
 - | "N/A" | |
 - | "Success" | |
 - | "Warning" | |
 - | "Failure" | |
 - | "Running" | |
certify_status | The certification status of the backup  | string | always
 - | "None" | |
 - | "Success" | |
 - | "Warning" | |
 - | "Failure" | |
 - | "Not Done" | |

The _target_data_ array properties are as follows:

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
GET /api/reports/backup/history/start_date=09/05/2014&end_date=09/08/2014
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response


```
{
  "show_source_report": true,
  "source_data": [
    {
      "app_name": "Xen",
      "certify_status": "None",
      "client_name": "XenPoolMaster-newName7",
      "complete": true,
      "database_name": "SmallMeaningless2DiskVM-Andrew",
      "elapsed_time": "00:00:47",
      "encrypted": false,
      "end_date": "Nov 9, 2015 11:44 am",
      "files": 3,
      "id": 586,
      "instance_name": "cb92d040-9a52-430e-a9d6-575643a2266f",
      "replication_status": "Completed",
      "size": 2049,
      "replicated_size": 2049,
      "start_date": "Nov 9, 2015 11:43 am",
      "replication_start_date": "Nov 9, 2015 11:44 am",
      "replication_end_date": "Nov 9, 2015 11:45 am",
      "replication_elapsed_time": "00:00:38",
      "status": "Success",
      "system_name": "AndrewXenUEB5-e7cf427c62a5",
      "type": "Full",
      "verify_status": "N/A"
    }
  ],
  "show_target_report": true,
  "target_data": [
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
(shortened for space)
    {
      "app_name": "VMware",
      "client_name": "vCenter-RRC",
      "database_name": "IsTheTopSpinning_1MB_restore",
      "encrypted": false,
      "id": 533903,
      "instance_name": "localhost.immed-sbs.local",
      "replicated_size": 1,
      "replication_start_date": "Sep 9, 2015 10:37 am",
      "replication_end_date": "Sep 9, 2015 10:37 am",
      "replication_elapsed_time": "00:00:00",
      "replication_status": "Failure",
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
    }
  ],
  "count": 44,
  "total": 44,
  "start": 1,
  "data": null,
  "timestamp": 1447992251
}
```
