# (GET)/certification/history/{id}

## Description

Returns detailed history of a job

## Request

### Syntax

```
GET /api/certification/history/{id}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```
## Response

200 success

### Parameters
Index | Value | Type | Returned
--- | --- | --- | ---
id | history id | long | always
job_id | job id | long | always
debug_trace | path to log | string | always
start_time | datetime job started | string | always
end_time | datetime job finished | string | always (may be empty)
operation | which mode the job operated in | string | always
result | result of job | string | always
detail | array of detailed info | array | always

** detail and sub_steps object format: **  

Index | Value | Type | Returned  
--- | --- | --- | ---  
description | | string | always (may be empty)
start_time | datetime substep started | string | always
end_time | datetime substep ended | string | always
name | name of substep | string | always
progress | percent of progress completed | long | always
result | result of substep | string | always
step_action | | string | always
sub_steps | array of substeps | array | always (may be empty)

## Examples

### Sample Request

```
GET /api/certification/history/247
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

HTTP Status 200 (OK)


```

{
    "history": {
        "debug_trace": "/usr/bp/logs.dir/rdr/rdrjob_1_Test_16370.log",
        "detail": {
            "description": "Finish",
            "end_time": "08/17/2016 04:37:23 pm",
            "name": "TestJobVMIR",
            "progress": 100,
            "result": "Failed",
            "start_time": "08/17/2016 04:37:00 pm",
            "step_action": "Job",
            "sub_steps": [
                {
                    "description": "",
                    "end_time": "08/17/2016 04:37:01 pm",
                    "name": "Get Job Data",
                    "progress": 100,
                    "result": "Successful",
                    "start_time": "08/17/2016 04:37:01 pm",
                    "step_action": "GetJobData",
                    "sub_steps": []
                },
                {
                    "description": "",
                    "end_time": "08/17/2016 04:37:22 pm",
                    "name": "Instant Recovery",
                    "progress": 100,
                    "result": "Failed",
                    "start_time": "08/17/2016 04:37:01 pm",
                    "step_action": "StartIR",
                    "sub_steps": [
                        {
                            "description": "This VM has no backups",
                            "end_time": "08/17/2016 04:37:22 pm",
                            "name": "Archie-UEB3",
                            "progress": 100,
                            "result": "Failed",
                            "start_time": "08/17/2016 04:37:02 pm",
                            "step_action": "VirtualMachine",
                            "sub_steps": []
                        }
                    ]
                },
                {
                    "description": "",
                    "end_time": "08/17/2016 04:37:22 pm",
                    "name": "Power Off VM",
                    "progress": 100,
                    "result": "Failed",
                    "start_time": "08/17/2016 04:37:22 pm",
                    "step_action": "PowerOffVM",
                    "sub_steps": [
                        {
                            "description": "The virtual machine was not found (Archie-UEB3 Ref is empty)",
                            "end_time": "08/17/2016 04:37:22 pm",
                            "name": "Archie-UEB3",
                            "progress": 100,
                            "result": "Failed",
                            "start_time": "08/17/2016 04:37:22 pm",
                            "step_action": "VirtualMachine",
                            "sub_steps": []
                        }
                    ]
                },
                {
                    "description": "",
                    "end_time": "08/17/2016 04:37:23 pm",
                    "name": "Remove all Virtual Machines",
                    "progress": 100,
                    "result": "Successful",
                    "start_time": "08/17/2016 04:37:23 pm",
                    "step_action": "RemoveAllVms",
                    "sub_steps": [
                        {
                            "description": "The virtual machine was not found (Archie-UEB3 Ref is empty)",
                            "end_time": "08/17/2016 04:37:23 pm",
                            "name": "Archie-UEB3",
                            "progress": 100,
                            "result": "Skip",
                            "start_time": "08/17/2016 04:37:23 pm",
                            "step_action": "VirtualMachine",
                            "sub_steps": []
                        }
                    ]
                },
                {
                    "description": "",
                    "end_time": "08/17/2016 04:37:23 pm",
                    "name": "End last Instant Recovery session",
                    "progress": 100,
                    "result": "Successful",
                    "start_time": "08/17/2016 04:37:23 pm",
                    "step_action": "StopIR",
                    "sub_steps": [
                        {
                            "description": "",
                            "end_time": "08/17/2016 04:37:23 pm",
                            "name": "Archie-UEB3",
                            "progress": 100,
                            "result": "Successful",
                            "start_time": "08/17/2016 04:37:23 pm",
                            "step_action": "VirtualMachine",
                            "sub_steps": []
                        }
                    ]
                }
            ]
        },
        "end_time": "08/17/2016 04:37:23 pm",
        "id": 247,
        "job_id": 1,
        "operation": "Test",
        "result": "Failed",
        "start_time": "08/17/2016 04:37:00 pm"
    },
    "timestamp": 1471646211
}


```