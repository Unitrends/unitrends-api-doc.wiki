# (GET)/alerts

## Description

Get the available alerts in the environment

## Request

### Syntax

```
GET /api/alerts
GET /api/alerts/{severity}
GET /api/alerts/open
GET /api/alerts/closed
GET /api/alerts/closed/{severity}
GET /api/alerts/open/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
/{severity} | return only the alerts with the specified severity | GET /api/alerts/notice
- | one of notice, warning, or error |
/open | return only open alerts |
/closed | return only closed alerts |
/open/{severity} | return only open alerts with the specified severity |
/closed/{severity} | return only closed alerts with the specified severity |
/{id}| return only the alert specified by id | GET /api/alerts/23
&order=<order> | order the alerts in descending (default) or ascending order by time | GET /api/alerts/?order=asc
&days=<days> | return alerts for <days> days (default 7) | GET /api/alerts/&days=3
- | returns alerts that have been _updated_ in the past <days> days |
&max_items=<max_items> | return up to <max_items> alerts | GET /api/alerts/&max_items=4
- | add a boolean property "more" of true to the output json if there are more alerts than returned by the API
&count=<count> | return <count> alerts from the core | GET /api/alerts/&count=4
- | unlike max_items, is more efficient but does not return the "more" property.
&sid=<sid> | return alerts for specified system id only | GET /api/alerts/?sid=1

## Response

200 success

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
id | alert ID | int | always
created | date/time at which the alert was created | string | always
updated | date/time at which the alert was created | string | always
message | alert text message | string | always
severity | severity of alert, either notice, warning, or error | string | always
resolved | has this alert been resovled? | boolean | always
source_id | source ID of alert | int | always
source_name | alert source name, e.g., Process, Disk | int | always


## Examples

### Sample Request

```
GET api/alerts
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```

{
    "data": [
        {
            "created": "2014-07-09T03:05:22-04:00",
            "id": 75,
            "message": "Update: Unitrends user interface version 7.5.0-0.2014061923.CentOS6 is available.  To install, go to Updates page in Settings->System, Updates, and Licensing.",
            "resolved": false,
            "severity": "warning",
            "sid": 1,
            "sname": "UEB-CentOS6-lmc",
            "source_id": 5,
            "source_name": "Process",
            "updated": "2014-07-21T03:02:46-04:00"
        },
        {
            "created": "2014-07-20T00:21:21-04:00",
            "id": 79,
            "message": "External Storage: Internal is Online",
            "resolved": true,
            "severity": "notice",
            "sid": 1,
            "sname": "UEB-CentOS6-lmc",
            "source_id": 6,
            "source_name": "Disk",
            "updated": "2014-07-21T15:53:15-04:00"
        },
        {
            "created": "2014-07-20T00:21:22-04:00",
            "id": 80,
            "message": "Process: Tasker has been started.",
            "resolved": true,
            "severity": "notice",
            "sid": 1,
            "sname": "UEB-CentOS6-lmc",
            "source_id": 5,
            "source_name": "Process",
            "updated": "2014-07-21T15:53:16-04:00"
        },
        {
            "created": "2014-07-20T00:21:23-04:00",
            "id": 81,
            "message": "Process: archiveDaemon is running",
            "resolved": true,
            "severity": "notice",
            "sid": 1,
            "sname": "UEB-CentOS6-lmc",
            "source_id": 5,
            "source_name": "Process",
            "updated": "2014-07-21T15:53:16-04:00"
        }
    ],
    "more": true,
    "timestamp": 1405973039
}

```
