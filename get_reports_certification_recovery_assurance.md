# (GET)/reports/certification/recovery_assurance or (GET)/reports/certification_recovery_assurance

## Description

Returns a report of the Recovery Point Objective (RPO), Recovery Time Objective (RTO), and historical backup certification details within the selected date range for the selected job.

## Request

### Syntax

```
GET /api/reports/certification/recovery_assurance/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Index | Value | Type | Required
--- | --- | --- | ---
certified_job_id | id of a particular certified (RDR) backup job | long | optional

Optional filters are as described in the overall reports API, [here](get_reports).

### Response

200 success

#### Parameters

The _data_ array properties are as follows:

Index | Value | Type | Returned
--- | --- | --- | ---
successful_certified_jobs | count of the number of certified backup jobs that were successful in the given time-frame | long | always
warning_certified_jobs | count of the number of certified backup jobs that completed with warnings in the given time-frame | long | always
failed_certified_jobs | count of the number of certified backup jobs that failed in the given time-frame | long | always
rpo_compliance | a percentage (given as a number between 0 and 100) of the returned jobs that met their RPO | long | always
rto_compliance | a percentage (given as a number between 0 and 100) of the returned jobs that met their RTO | long | always
jobs | information about certified backup jobs over the given time-frame | array | always

The _jobs_ sub-array includes:

Index | Value | Type | Returned
--- | --- | --- | ---
system_name | system name | string | always
client_name | client name | string | always
instance_name | instance_name | string | always (may be an empty string)
asset_type | type of asset | string | always
certified_job_name | name of the certified backup (RDR) job that performed the certification | string | always
certifying_system_name | name of the system that the certified backup (RDR) job was performed form (the system that has the RDR daemon running on it)  | string | always
job_start_date | formatted start date of the certified backup (RDR) job that performed the certification  | string | always
job_status | whether the certified backup (RDR) job that performed the certification finished with a result/status of 'Success', 'Warning', or 'Failure' | string | always
rpo | formatted time of the Recovery Point Objective (RPO) | string | always
actual_recovery_point_time | formatted time of how long ago the actual recovery point was (RPO) | string | always
rto | formatted time of the Recovery Time Objective (RTO) | string | always
actual_recovery_time | formatted time of the actual time (RTO) that the recovery took | string | always


### Example

#### Sample Request

```
GET /api/reports/certification/recovery_assurance
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response


```
{
  "count": 5,
  "total": 5,
  "start": 1,
  "data": {
    "successful_certified_jobs": 2,
    "warning_certified_jobs": 1,
    "failed_certified_jobs": 2,
    "rpo_compliance": 40,
    "rto_compliance": 60,
    "jobs": [
      {
        "system_name": "UEB1",
        "client_name": "Dummy-ESX-server",
        "instance_name": "exampleVM-1",
        "asset_type": "VMware:VM",
        "certified_job_name": "RDR-Job-1",
        "certifying_system_name": "UEB1",
        "job_start_date": "Jan 6, 2016 6:11 pm",
        "job_status": "Success",
        "rpo": "10 hours",
        "actual_recovery_point_time": "8 hours",
        "rto": "20 minutes",
        "actual_recovery_time": "7 minutes"
      },
      {
        "system_name": "UEB1",
        "client_name": "Dummy-ESX-server",
        "instance_name": "exampleVM-2",
        "asset_type": "VMware:VM",
        "certified_job_name": "RDR-Job-1",
        "certifying_system_name": "UEB1",
        "job_start_date": "Jan 6, 2016 6:11 pm",
        "job_status": "Success",
        "rpo": "10 hours",
        "actual_recovery_point_time": "9 hours",
        "rto": "20 minutes",
        "actual_recovery_time": "14 minutes"
      },
      {
        "system_name": "UEB1",
        "client_name": "Dummy-ESX-server",
        "instance_name": "exampleVM-3",
        "asset_type": "VMware:VM",
        "certified_job_name": "RDR-Job-2",
        "certifying_system_name": "UEB1",
        "job_start_date": "Jan 6, 2016 6:11 pm",
        "job_status": "Warning",
        "rpo": "5 hours",
        "actual_recovery_point_time": "11 hours",
        "rto": "45 minutes",
        "actual_recovery_time": "44 minutes"
      },
      {
        "system_name": "UEB2",
        "client_name": "Dummy-ESX-server",
        "instance_name": "exampleVM-4",
        "asset_type": "VMware:VM",
        "certified_job_name": "RDR-Job-3",
        "certifying_system_name": "UEB1",
        "job_start_date": "Jan 5, 2016 12:00 am",
        "job_status": "Failure",
        "rpo": "20 hours",
        "actual_recovery_point_time": "N/A",
        "rto": "55 minutes",
        "actual_recovery_time": "N/A"
      },
      {
        "system_name": "UEB2",
        "client_name": "Dummy-ESX-server",
        "instance_name": "exampleVM-5",
        "asset_type": "VMware:VM",
        "certified_job_name": "RDR-Job-3",
        "certifying_system_name": "UEB1",
        "job_start_date": "Jan 5, 2016 12:00 am",
        "job_status": "Failure",
        "rpo": "20 hours",
        "actual_recovery_point_time": "N/A",
        "rto": "2 hours 6 minutes",
        "actual_recovery_time": "N/A"
      }
    ]
  },
  "timestamp": 1452121884
}

```
