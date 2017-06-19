# (GET)/reports/recovery_assurance

## Description

Get the RDR reports information (available from UEB-RS version 9.2.0)

## Request

### Syntax

```
GET /api/reports/recovery_assurance/?end_date=<mm/dd/yyyy>&start_date=<mm/dd/yyyy>&sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
sid={system ID} |  Run reports for the specified system only | /api/reports/recovery_assurance/?sid=1
start_date={date} | Return report information starting on specified date | /api/reports/recovery_assurance/?start_date=06/15/2016
end_date={date} | Return report information ending on specified date | /api/reports/recovery_assurance/?end_date=06/17/2016
format | return data as a table of JSON objects (raw), a csv-file (csv) or a pdf
count | return a maximum of count rows of data


### Response

200 success

#### Parameters

The Recovery Assurance reports API returns information about all the RDR/Data Copy Access (DCA) jobs that ran between a certain time span. If no start and end dates are passed, it will return information about ALL the RDR jobs that have ran (this can be time consuming)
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
GET /api/reports/recovery_assurance/?end_date=06%2F15%2F2016&&start_date=06%2F15%2F2016&sid=1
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
      "id": 2,
      "job_id": 1,
      "start_time": "2016-06-19T03:00:00.658702",
      "end_time": "2016-06-19T03:02:22.196507",
      "result": "Successful",
      "operation": "Test",
      "job_name": "DCA_0617"
    },
    {
      "id": 1,
      "job_id": 1,
      "start_time": "2016-06-17T13:48:56.684252",
      "end_time": "2016-06-17T13:50:30.20462",
      "result": "Successful",
      "operation": "Test",
      "job_name": "DCA_0617"
    }
  ],
  "timestamp": 1466433855
}
```