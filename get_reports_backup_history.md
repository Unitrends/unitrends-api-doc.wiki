# (GET)/reports/backup/history _or_ (GET)/reports/backup_history

## Description

Returns a list of backups for the specified time range (or all days if not specified).  As with all reports, data can be returned as JSON objects, or as a CSV or PDF file the user can download.

## Request

### Syntax

```
GET /api/reports/backup/history/?sid={sid}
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
joborder_name | name of joborder associated with this backup*** | string | always, empty string if not defined
- | *** - not in first-out | |
type | backup type, nicely formatted | string | always
 - | for Exchange,  e.g., "Full" instead of "Exchange Full" |
 - | for VMware, e.g., "Full" instead of "VMware Full" |
 - | for file-level, "Full" instead of "Master" |
start_date| formatted start date and time | string | always
end_date | formatted end date and time | string | always
elapsed_time | Elapsed backup time, formatted nicely | string | always
complete | Backup is complete? | boolean | always
status | Status of backup | string | always
 - | "Success" | |
 - | "Warning" | |
 - | "Failure" | |
 - | "Running" | |
size | Size of backup in MB | double | always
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

### Example

#### Sample Request

```
GET /api/reports/backup/history/start_date=09/05/2014&end_date=09/08/2014
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response


```

{
    "start": 1,
    "count": 2,
    "total": 2,
    "data": [
        {
            "app_name": "VMware",
            "certify_status": "None",
            "client_name": "vCenter-RRC",
            "complete": true,
            "database_name": "win7-32",
            "elapsed_time": "00:18:02",
            "encrypted": false,
            "end_date": "Sept 22, 2014 6:58 PM",
            "files": 1,
            "id": 530,
            "instance_name": "my-vCenter",
            "replication_status": "N/A",
            "size": 4230,
            "start_date": "Sept 22, 2014 6:40 PM",
            "status": "Success",
            "system_name": "CentOS6-UEB",
            "type": "Full",
            "verify_status": "Success"
        },
        {
            "app_name": "file-level",
            "certify_status": "None",
            "client_name": "Windows2012-test",
            "complete": true,
            "database_name": "",
            "elapsed_time": "00:14:58",
            "encrypted": false,
            "end_date": "Sept 22, 2014 5:50 PM",
            "files": 104,
            "id": 520,
            "instance_name": "",
            "replication_status": "Success",
            "size": 359,
            "start_date": "Sept 22, 2014 5:35 PM",
            "status": "Success",
            "system_name": "CentOS6-UEB",
            "type": "Incremental",
            "verify_status": "Success"
        }
    ]
}



```
