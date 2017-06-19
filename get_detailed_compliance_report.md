# (GET)/reports/compliance/{id}

## Description

Get detailed compliance information for a single RDR job (available from UEB-RS version 9.2.0)
The 'id' is available from the list of jobs that are return when the full Compliance report is retrieved

## Request

### Syntax

```
GET /api/reports/compliance/?id={id}&sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
id={id} | Return detailed information for this 'id' | /api/reports/compliance/?id=50


### Response

200 success

#### Parameters

Only the 'id' is the needed parameter

### Examples

Below is an example output -

#### Sample Request

```
GET /api/reports/compliance/?id=2&sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response

Below is the sample response for a job having 3 VMs -

```
{
  "0": {
    "job_id": 2,
    "job_name": "DCA_3VMs",
    "id": 30,
    "name": "50G-Ubuntu",
    "rpo_actual": "2h 46m ",
    "rto_actual": "",
    "rpo_status": "Warning",
    "rto_status": "Failed",
    "profile_rto": "34 h",
    "profile_rpo": "2 h",
    "profile_name": "Prof_0622"
  },
  "1": {
    "job_id": 2,
    "job_name": "DCA_3VMs",
    "id": 31,
    "name": "200MB_ThckEagr",
    "rpo_actual": "9h 4m ",
    "rto_actual": "",
    "rpo_status": "Warning",
    "rto_status": "Failed",
    "profile_rto": "34 h",
    "profile_rpo": "2 h",
    "profile_name": "Prof_0622"
  },
  "2": {
    "job_id": 2,
    "job_name": "DCA_3VMs",
    "id": 32,
    "name": "100MB_CBTOG",
    "rpo_actual": "9h 4m ",
    "rto_actual": "",
    "rpo_status": "Warning",
    "rto_status": "Failed",
    "profile_rto": "34 h",
    "profile_rpo": "2 h",
    "profile_name": "Prof_0622"
  },
  "timestamp": 1466784300
}
```