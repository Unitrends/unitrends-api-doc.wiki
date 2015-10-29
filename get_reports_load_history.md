# (GET)/reports/system/load_history _or_ (GET)/reports/load_history

## Description

Returns a history of load average for the selected system.

## Request

### Syntax

```
GET /api/reports/system/load_history/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

A system ID (sid) is required for this report.

Optional filtering is so that the user can specify, as with other reports, the start_date and the end_date for which report data is to be returned.

### Response

200 success

#### Parameters

The data set is returned as the following elements:

Index | Value | Type | Returned
--- | --- | --- | ---
day | formatted day string | string | always
time | formatted time of day string | string | always
load | load value at this time | float | always

In addition, two properties are returned for the overall data set that describe the load threshold values for the system.

Index | Value | Type | Returned
--- | --- | --- | ---
overload_threshold | load level above which the system is considered overloaded | float | always
warning_threshold | load level for which system is considered loaded but not yet overloaded | float | always

### Example

#### Sample Request

```
GET /api/reports/system/load_history/?sid=1&start_date=10/05/2015&end_date=10/08/2015"
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response


```
{
  "overload_threshold": 2,
  "warning_threshold": 1,
  "count": 4,
  "total": 4,
  "start": 1,
  "data": [
    {
      "day": "10/07/2015",
      "load": 0.270804659,
      "time": "09:45:00 am",
      "system_name": "REST_API_UEB"
    },
    {
      "day": "10/07/2015",
      "load": 0.77652388946,
      "time": "10:00:00 am",
      "system_name": "REST_API_UEB"
    },
    {
      "day": "10/08/2015",
      "load": 1.3961635036,
      "time": "10:15:00 am",
      "system_name": "REST_API_UEB"
    },
    {
      "day": "10/08/2015",
      "load": 0.79122408578,
      "time": "10:30:00 am",
      "system_name": "REST_API_UEB"
    }
  ],
  "timestamp": 1418053325
}


```
