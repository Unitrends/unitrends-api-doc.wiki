# (GET)/jobs/system

## Description

Get the system jobs, over a specified date range (default 7 days).  If the system ID is not specified, returns the system job list for all systems in the environment.

This API returns the same data as the audit history API, [GET /audits](get_audits).

## Request

### Syntax

```
GET /api/jobs/system/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Additional filters are:

Filter name | Description | Example
----- | ---- | -----
&start_date={date} | return system job history since date={date}| /jobs/history/system/?sid=1&start_date={date}
&format=csv | return job history in CSV format instead of JSON | /jobs/history/?format=csv


### Response

200 success

#### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
notification_id | id of notification event | long | always
event_time | Timestamp indicating when event occured | string | always
category | notification category | string | always
username | username | string | always
system | hostname of system that originated the event | string | always
message | text of notification | string | always

### Examples

#### Sample Request

```
GET /api/jobs/systems
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response
```
{
    "data": [
        {
            "category": "Core",
            "comment": "Successful login.",
            "date": "09/18/2014",
            "notificaton_id": 483,
            "system_id": 1,
            "system_name": "UEB-CentOS6",
            "time": "07:19:06 am",
            "user": "root"
        },
        {
            "category": "Core",
            "comment": "Failed login attempt.",
            "date": "09/18/2014",
            "notificaton_id": 483,
            "system_id": 1,
            "system_name": "UEB-CentOS6",
            "time": "03:24:02 am",
            "user": "None (bypass)"
        }
    ],
    "timestamp": 1405038913
}


```