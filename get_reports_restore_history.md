# (GET)/reports/restore/history _or_ (GET)/reports/restore_history

## Description

Returns a list of restores for the specified time range (or all days if not specified).  As with all reports, data can be returned as JSON objects, or as a CSV or PDF file the user can download.

## Request

### Syntax

```
GET /api/reports/restore/history/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters are as described in the overall reports API, [here](get_reports).

### Response

200 success

#### Parameters
Index | Value | Type | Returned
--- | --- | --- | ---
client_name | name of client  | string | always
app_name | application name | string | always
instance_name | Name of instance or server name | string | always, empty string if not defined
database_name | Name of database, storage group, or VM | string | always, empty string if not defined
system_name | name of system/appliance on which backup is associated  | string | always
joborder_name | name of joborder associated with this restore*** | string | always, empty string if not defined
- | *** - not in first-out | |
type | backup type, nicely formatted | string | always
 - | for Exchange,  e.g., "Full" instead of "Exchange Full" |
 - | for VMware, e.g., "Full" instead of "VMware Full" |
 - | for file-level, "Full" instead of "Master" |
start_date| formatted restore start date and time | string | always
end_date | formatted restore end date and time | string | always
elapsed_time | Elapsed restore time, formatted nicely | string | always
complete | Restore is complete? | boolean | always
status | Status of restore | string | always
 - | "Success" | |
 - | "Warning" | |
 - | "Failure" | |
 - | "Running" | |
size | Size of restore in MB | double | always
files | Number of files restored  | long | for file types
id | Backup id | long | optional


### Example

#### Sample Request

```
GET /api/reports/restore/history/start_date=09/05/2014&end_date=09/08/2014
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response


```

{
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
            "size": 4230,
            "start_date": "Sept 22, 2014 6:40 PM",
            "status": "Success",
            "system_name": "CentOS6-UEB",
            "type": "Full"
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
            "size": 359,
            "start_date": "Sept 22, 2014 5:35 PM",
            "status": "Success",
            "system_name": "CentOS6-UEB",
            "type": "Incremental"
        }
    ]
}



```
