# (GET)/reports/compliance

## Description

Get the complete RDR Compliance report information (available from UEB-RS version 9.2.0)

## Request

### Syntax

```
GET /api/reports/compliance/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
sid={system ID} |  Run reports for the specified system only | /api/reports/recovery_assurance/?sid=1
format | return data as a table of JSON objects (raw), a csv-file (csv) or a pdf
count | return a maximum of count rows of data


### Response

200 success

#### Parameters

The Compliance report will return the compliance information for all the RDR/Data Copy Access (DCA) jobs.
No parameters are needed since this always return the information at the current time.
The data returned is in the following form:

# TODO - Change this format to match that of what is returned for RDR reports
Index | Value | Type | Returned
--- | --- | --- | ---
name | name of report | string | always
title | report title | string | always
desc | report description | string | always
cols | columns for the report, formatted as data name and data time | array | always
extra_cols | optional columns for the report | array | always
pdf_url | url of pdf on the system | string | if the format is pdf

The columns are returned in an array, with the property name being the property returned by the actual report and the value being the data type of the value, e.g., string, long, boolean, etc.

### Examples

#### Sample Request

```
GET /api/reports/compliance/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response

```
{
  "count": 2,
  "total": 2,
  "data": [
    {
      "id": 1,
      "name": "DCA_Sched",
      "rpo_actual": "67d 2h ",
      "rpo_status": "Warning",
      "rto_actual": "",
      "rto_status": "Failed",
      "profile_rto": "34 h",
      "profile_rpo": "2 h",
      "profile_name": "Prof_0622"
    },
    {
      "id": 2,
      "name": "DCA_3VMs",
      "rpo_actual": "9h ",
      "rpo_status": "Warning",
      "rto_actual": "",
      "rto_status": "Failed",
      "profile_rto": "34 h",
      "profile_rpo": "2 h",
      "profile_name": "Prof_0622"
    }
  ],
  "timestamp": 1466784095
}
```