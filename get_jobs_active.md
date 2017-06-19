# (GET)/jobs/active/{job-type}

## Description

Get the active jobs, optionally by a specified job-type.  Valid job types are _archive, backup_, _replication_, _restore_, _ir_ (instant recovery), _flr_ (file-level recovery), and _dca_ (data copy access ,aka certification).

For replication jobs, the data returned is built using the BPL APIs to get the replication queue, find active jobs, and correlate their operations using the API to get operations.  This is very similar to the web service used by the replication dashboard.

## Request

### Syntax

```
GET /api/jobs/active/{type}
GET /api/jobs/active/archive
GET /api/jobs/active/backup
GET /api/jobs/active/restore
GET /api/jobs/active/replication
GET /api/jobs/active/ir
GET /api/jobs/active/flr
GET /api/jobs/active/certification
GET /api/jobs/active/backup-copy
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Valid job types are:  backup, restore, replication, ir, flr, certification (ReliableDR) and backup-copy (archive and replication jobs).  If the job type is not specified, all active jobs are returned.


### Response

200 success

#### Parameters

[Provide description of all return values here]

### Examples

#### Sample Request

```
GET /api/jobs/active/backup
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response
```
{
    "data": [
        {
            "id": 22247,
            "name": "Incremental Backup",
            "status": "Active",
            "comment": "Elapsed time: 5 hours 31 minutes ",
            "percent_complete": 1,
            "start_date": "01/26/2015 11:05:40 am",
            "mode": "Full",
            "type": "backup",
            "application": "",
            "client_name": "UEB213",
            "instance_name": "File-level",
            "asset_name": "UEB213",
            "duration": "05:31:38",
            "suspendable": false,
            "resumable": false,
            "system_id": 8,
            "system_name": "UEB213"
        }, 
    ],
}
```
#### Sample Archive Jobs Request

```
GET api/jobs/active/archive
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Archive Jobs Response
```
{
    "data": [
        {
            "id": 1539,
            "name": "On-Demand",
            "status": "Successful",
            "comment": "Successfully wrote 1 archive",
            "percent_complete": 0,
            "start_date": "04/25/2015 06:36:14 pm",
            "mode": "archive",
            "type": "archive",
            "application": "Archive",
            "client_name": "Sonja203",
            "instance_name": "Archive",
            "asset_name": "Archive",
            "duration": "00:00:18",
            "suspendable": false,
            "resumable": false,
            "system_id": 1,
            "system_name": "Sonja203"
        }
    ],
}

```
#### Sample Instant Recovery Jobs Request

```
GET api/jobs/active/ir
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Instant Recovery Jobs Response
```
{
    "data": {
        "id": "40.ir",
        "name": "IR of Hyper-V 2008 R2",
        "status": "dead",
        "comment": "Error retrieving detail.",
        "percent_complete": 0,
        "start_date": "2014-11-16T08:18:28-05:00",
        "mode": "Instant Recovery",
        "type": "restore",
        "application": "VMware",
        "client_name": "localhost.immed-sbs.local",
        "instance_name": "Hyper-V 2008 R2",
        "asset_name": "Hyper-V 2008 R2",
        "audit": "true",
        "unique": "true",
        "suspendable": false,
        "resumable": false,
        "system_id": 1,
        "system_name": "UEB202"
    },
}

```
#### Sample File Level Recovery Jobs Request
```
GET api/jobs/active/flr
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample File Level Recovery Jobs Response
```
{
    "data": [
        {
            "id": "51.flr",
            "name": "FLR of Exchange 2007",
            "status": "available",
            "comment": null,
            "percent_complete": 100,
            "start_date": "2015-01-26T16:46:01-05:00",
            "mode": "FLR",
            "type": "Restore",
            "application": "VMware",
            "client_name": "localhost.immed-sbs.local",
            "instance_name": "Exchange 2007",
            "asset_name": "Exchange 2007",
            "available_targets": "smb;iscsi;",
            "iscsi_details": "192.168.233.202/iscsi_flr",
            "share_details": "\\192.168.233.202\flr51",
            "unique": "smb;iscsi;",
            "suspendable": false,
            "resumable": false,
            "system_id": 1,
            "system_name": "UEB202"
        }
     ]
 }

```
#### Sample Replication Jobs Request

```
GET api/jobs/active/replication
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Replication Jobs Response
```
{
    Initial pass - final TBD.

    "active_jobs": 3,
    "timestamp": 1405038913,
    "data": [
            {
                "id": 51904,
                "client_name": "mynas-NAS",
                "instance_name": "file-level",
                "system_name": "UEB-1",
                "type": "replication",
                "schedule_name": "Replication Job",
                "mode": "Full",
                "sid": 2,
                "name": "Target Procesing (4/4)",
                "target": "UnitrendsCloud-1",
                "backup_id": 49042,
                "size": 3136,
                "data_written": 2142,
                "start_date": "2014-10-22T08:09:06-4:00",
                "duration": "01:28:16",
                "percent_complete": "68.3%",
                "phase_start_date": "2014-10-23T01:09:06-4:00",
                "phase_completion": "2 minutes",
                "phase_elapsed_time": "00:14:02",
                "status": "running",
                "suspendable": false,
                "cancellable": true
              }
}

```

#### Sample Certification Jobs Request

```
GET api/jobs/active/certification
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```
#### Sample Certification Jobs Response
```
{
    "data": [
        {
            "cancellable": true,
            "children": [
                {
                    "children": [],
                    "description": "",
                    "end_date": "10/26/2016 11:35:05 am",
                    "name": "Get Job Data",
                    "progress": 100,
                    "result": "Successful",
                    "start_date": "10/26/2016 11:35:04 am",
                    "step_action": "GetJobData"
                },
                {
                    "children": [
                        {
                            "children": [],
                            "description": "",
                            "end_date": null,
                            "name": "Archie-UEB3",
                            "progress": 0,
                            "result": "Running",
                            "start_date": "10/26/2016 11:35:05 am",
                            "step_action": "VirtualMachine"
                        }
                    ],
                    "description": "",
                    "end_date": null,
                    "name": "Instant Recovery",
                    "progress": 0,
                    "result": "Running",
                    "start_date": "10/26/2016 11:35:05 am",
                    "step_action": "StartIR"
                }
            ],
            "comment": "",
            "duration": "00:00:06",
            "id": "6.dca",
            "mode": "Test",
            "name": "updateVMTest2",
            "percent_complete": 16,
            "process_id": "18758",
            "resumable": false,
            "start_date": "10/26/2016 11:35:04 am",
            "status": "Active",
            "step_action": "Job",
            "suspendable": true,
            "system_id": 1,
            "system_name": "source",
            "type": "certification"
        }
    ],
    "timestamp": 1460042170
}
```