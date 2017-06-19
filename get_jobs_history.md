# (GET)/jobs/history/{type}

## Description

Get the job history, over a specified date range, optionally by a specified job-type.

## Request

### Syntax

```
GET /api/jobs/history/{type}/{result}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Valid job types are:  backup, restore, replication, ir, flr, and certification.  If the job type is not specified, all jobs are included in the job history over the specified time period.

Additional filters are:

Filter name | Description | Example
----- | ---- | -----
&start_date={date} | return job history since date {date} | /jobs/history/backup/?start_date="07/14/2014"
&end_date={date} | return job history through date {date} | /jobs/history/backup?end_date="08/27/2014"
&include_on_demand=false | do not return On Demand jobs | /jobs/history/?include_on_demand=false
&include_disabled=false | do not return jobs run from currently disabled schedules | /jobs/history/?include_disabled=false
&format=csv | return job history in CSV format instead of JSON | /jobs/history/?format=csv
&include_metadata=true | return metadata replication jobs | /jobs/history/?include_metadata=true
&showFlat=true | return jobs in flattened arrays (no nesting) | /jobs/history/?showFlat=true
&sort={order} | short jobs in either (asc)ending or (desc)ending order. Requires &showFlat=true. | /jobs/history/?showFlat=true&sort=asc
 | | /jobs/history/?showFlat=true&sort=desc
&limit={limit} | maximum number of jobs to return. Requires &showFlat=true and &sort={order] | /jobs/history/??showFlat=true&sort=desc&limit=250



### Response

200 success

#### Parameters

[Provide description of all return values here]

### Examples

#### Sample Request

```
GET /api/jobs/history/?sid=7&start_date=12/11/14
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response
```
{
    {
    "data": [
        {
            "client_name": "vCenter-RRC",
            "app_name": "VMware",
            "description": "mmbTest",
            "duration": "n/a",
            "start_date": "12/11/2014 12:00:00 am",
            "failures": 2,
            "name": "mmbTest",
            "system_name": "Michelle213",
            "system_id": 7,
            "backups": [
                {
                    "message": "Failed",
                    "primary_name": "vCenter_VCD_MAIN",
                    "secondary_name": "dsfs",
                    "start_time": "12/11/2014 03:00:00 AM",
                    "failed": true,
                    "type": "vmware full",
                    "files": "",
                    "size": "",
                    "backup_id": 19011
                },
                {
                    "message": "Failed",
                    "primary_name": "vCenter_VCD_MAIN",
                    "secondary_name": "dsfs",
                    "start_time": "12/12/2014 03:00:00 AM",
                    "failed": true,
                    "type": "vmware full",
                    "files": 1,
                    "size": 0,
                    "backup_id": 19037
                }
            ]
        },
        {
            "client_name": "Michelle213",
            "app_name": "file-level",
            "description": "mmbtest",
            "duration": "n/a",
            "start_date": "12/11/2014 12:00:00 am",
            "failures": 1,
            "name": "mmbtest",
            "system_name": "Michelle213",
            "system_id": 7,
            "backups": [
                {
                    "message": "Backup failed: out of space. Please delete older backups or modify retention limits to increase available space.",
                    "primary_name": "Michelle213",
                    "secondary_name": "",
                    "start_time": "12/11/2014 03:30:00 AM",
                    "failed": true,
                    "type": "master",
                    "files": 54324,
                    "size": 0,
                    "backup_id": 19012
                }
            ]
        }
    ],
    "timestamp": 1418385745
}
```

#### Sample Request

```
GET /api/jobs/history/restore
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response
```
{
    "active_jobs": 3,
    "postprocess_count": 0,
    "timestamp": 1405038913,
    "data": [
        {
                "name": "Restore Job",
                "type": "Restore",
                "mode": "Full",
                "status": "Running",
                "client_name": "vCenter-RRC",
                "instance_name": "Your-VM",
                "schedule_name": null,
                "start_date": "2014-07-09T04:29:13-04:00",
                "duration": "1:27:23",
                "system_name": "UEB-CentOS6",
                "comment": "Restore Your-VM....",
                "current_speed": 1234567,
                "average_speed": 0,
                "finish_date": null,
                "time_remaining": null,
                "data_written": 3412345,
                "dedupe": null,
                "percent_complete": 21,
                "total_storage": 23,
                "id": 483,
                "system_id": 1,
                "schedule_id": null
        }
}

```

#### Sample Request

```
GET /api/jobs/history/certification
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response
```
{
    "count": 1,
    "data": [
        {
            "duration": "00:00:23",
            "end_time": "07/30/2016 01:07:23 pm",
            "id": 101,
            "job_id": 1,
            "name": "CertificationJob1",
            "operation": "Test",
            "sort_start_time": 1469898420,
            "start_time": "07/30/2016 01:07:00 pm",
            "status": "Failed",
            "system_id": 1,
            "type": "certification"
        }
    ],
    "limited": true,
    "timestamp": 1470425337
}
```