# (GET)/reports/recovery_assurance/{id}

## Description

Get detailed information for a RDR job (available from UEB-RS version 9.2.0)
The 'id' is available from the list of jobs that are return when the Recovery Assurance report first runs

## Request

### Syntax

```
GET /api/reports/recovery_assurance/?id={id}&sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
id={id} | Return detailed information for this 'id' | /api/reports/recovery_assurance/?id=50


### Response

200 success

#### Parameters

Only the 'id' is the needed parameter

### Examples

Below is an example output -

#### Sample Request

```
GET /api/reports/recovery_assurance/?id=50&sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response

```
{
  "id": 50,
  "job_id": 1,
  "start_time": "2016-06-22T14:00:07.387535",
  "end_time": "2016-06-22T14:01:04.142929",
  "result": "Successful",
  "detail": {
    "stepAction": "Job",
    "name": "DCA_0622",
    "result": "Successful",
    "progress": 100,
    "startTime": "2016-06-22T14:00:07.387535-04:00",
    "endTime": "2016-06-22T14:01:04.142878-04:00",
    "description": "Finish",
    "subSteps": [
      {
        "stepAction": "GetJobData",
        "name": "Get Job Data",
        "result": "Successful",
        "progress": 100,
        "startTime": "2016-06-22T14:00:07.898506-04:00",
        "endTime": "2016-06-22T14:00:08.310027-04:00",
        "description": "",
        "subSteps": []
      },
      {
        "stepAction": "StartIR",
        "name": "Instant Recovery",
        "result": "Successful",
        "progress": 100,
        "startTime": "2016-06-22T14:00:08.412646-04:00",
        "endTime": "2016-06-22T14:00:48.978707-04:00",
        "description": "",
        "subSteps": [
          {
            "stepAction": "VirtualMachine",
            "name": "VMX10-Win-7",
            "result": "Successful",
            "progress": 100,
            "startTime": "2016-06-22T14:00:08.713605-04:00",
            "endTime": "2016-06-22T14:00:48.976549-04:00",
            "description": "",
            "subSteps": []
          }
        ]
      },
      {
        "stepAction": "ReconfigureResources",
        "name": "Reconfigure Resources",
        "result": "Successful",
        "progress": 100,
        "startTime": "2016-06-22T14:00:49.081171-04:00",
        "endTime": "2016-06-22T14:00:58.967147-04:00",
        "description": "",
        "subSteps": [
          {
            "stepAction": "VirtualMachine",
            "name": "VMX10-Win-7",
            "result": "Successful",
            "progress": 100,
            "startTime": "2016-06-22T14:00:49.082425-04:00",
            "endTime": "2016-06-22T14:00:58.967097-04:00",
            "description": "",
            "subSteps": []
          }
        ]
      },
      {
        "stepAction": "PowerOnVM",
        "name": "Power On VM",
        "result": "Successful",
        "progress": 100,
        "startTime": "2016-06-22T14:00:59.07098-04:00",
        "endTime": "2016-06-22T14:00:59.094647-04:00",
        "description": "",
        "subSteps": [
          {
            "stepAction": "BootOrder",
            "name": "Boot order: group 0",
            "result": "Successful",
            "progress": 100,
            "startTime": "2016-06-22T14:00:59.090227-04:00",
            "endTime": "2016-06-22T14:00:59.09317-04:00",
            "description": "",
            "subSteps": [
              {
                "stepAction": "VirtualMachine",
                "name": "VMX10-Win-7",
                "result": "Skip",
                "progress": 100,
                "startTime": "2016-06-22T14:00:59.090837-04:00",
                "endTime": "2016-06-22T14:00:59.091449-04:00",
                "description": "The VM is not configured to be powered on ",
                "subSteps": []
              }
            ]
          }
        ]
      },
      {
        "stepAction": "PowerOffVM",
        "name": "Power Off VM",
        "result": "Successful",
        "progress": 100,
        "startTime": "2016-06-22T14:00:59.196025-04:00",
        "endTime": "2016-06-22T14:00:59.198214-04:00",
        "description": "",
        "subSteps": [
          {
            "stepAction": "VirtualMachine",
            "name": "VMX10-Win-7",
            "result": "Skip",
            "progress": 100,
            "startTime": "2016-06-22T14:00:59.197162-04:00",
            "endTime": "2016-06-22T14:00:59.198142-04:00",
            "description": "The VM is not configured to be powered on ",
            "subSteps": []
          }
        ]
      },
      {
        "stepAction": "RemoveAllVms",
        "name": "Remove all Virtual Machines",
        "result": "Successful",
        "progress": 100,
        "startTime": "2016-06-22T14:00:59.40049-04:00",
        "endTime": "2016-06-22T14:01:01.49608-04:00",
        "description": "",
        "subSteps": [
          {
            "stepAction": "VirtualMachine",
            "name": "VMX10-Win-7",
            "result": "Successful",
            "progress": 100,
            "startTime": "2016-06-22T14:00:59.402809-04:00",
            "endTime": "2016-06-22T14:01:01.496004-04:00",
            "description": "",
            "subSteps": []
          }
        ]
      },
      {
        "stepAction": "StopIR",
        "name": "End last Instant Recovery session",
        "result": "Successful",
        "progress": 100,
        "startTime": "2016-06-22T14:01:01.597025-04:00",
        "endTime": "2016-06-22T14:01:03.810287-04:00",
        "description": "",
        "subSteps": [
          {
            "stepAction": "VirtualMachine",
            "name": "VMX10-Win-7",
            "result": "Successful",
            "progress": 100,
            "startTime": "2016-06-22T14:01:01.597547-04:00",
            "endTime": "2016-06-22T14:01:03.810247-04:00",
            "description": "",
            "subSteps": []
          }
        ]
      },
      {
        "stepAction": "FinishJob",
        "name": "Update job RPO/RTO",
        "result": "Successful",
        "progress": 100,
        "startTime": "2016-06-22T14:01:04.113634-04:00",
        "endTime": "2016-06-22T14:01:04.141473-04:00",
        "description": "",
        "subSteps": []
      }
    ]
  },
  "debug_trace": "/usr/bp/logs.dir/rdr/rdrjob_1_Test_1407.log",
  "operation": "Test",
  "timestamp": 1466624767
}
```