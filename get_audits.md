# (GET)/audits

## Description

Get the audit history

## Request

### Syntax

```
GET /api/audits
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Valid filters for the audit history include:

Filter name | Description | Example
----- | ---- | -----
&start_date={date} | return audit log entries since {date} | /audits/?start_date="09/14/2014"
&end_date={date} | return audit log entries through date {date} | /audits/?start_date="11/22/2014"&end_date="11/27/2014"
&include_logins | return login notifications | /audits/?include_logins


## Response

200 success

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
notification_id | id of notification event | long | always
event_time | Timestamp indicating when event occured | string | always
category | notification category | string | always
username | username | string | always
system | hostname of system that originated the event | string | always
message | text of notification | string | always

## Examples

### Sample Request

```
GET /api/audits
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```
[
    {
        "notification_id": 141,
        "event_time": "2014-04-26 07:05:00.501736",
        "category": "Management",
        "username": "None (bypass)",
        "system": "Sonja201",
        "message": "Agent 7.4.0-0 is available for UX25."
    },
    {
        "notification_id": 141,
        "event_time": "2014-04-26 07:04:58.820533",
        "category": "Management",
        "username": "None (bypass)",
        "system": "Sonja201",
        "message": "Agent 7.4.0-0 is available for UX20."
    },
    {
        "notification_id": 141,
        "event_time": "2014-04-26 07:04:57.995847",
        "category": "Management",
        "username": "None (bypass)",
        "system": "Sonja201",
        "message": "Agent 7.4.0-0 is available for RRC_AD."
    },
    {
        "notification_id": 141,
        "event_time": "2014-04-25 12:24:32.305256",
        "category": "Management",
        "username": "None (bypass)",
        "system": "Sonja201",
        "message": "Agent 7.4.0-0 is available for RRC_AD."
    },
    {
        "notification_id": 141,
        "event_time": "2014-04-25 12:24:32.188491",
        "category": "Management",
        "username": "None (bypass)",
        "system": "Sonja201",
        "message": "Agent 7.4.0-0 is available for UX25."
    },
    {
        "notification_id": 141,
        "event_time": "2014-04-25 12:24:32.039609",
        "category": "Management",
        "username": "None (bypass)",
        "system": "Sonja201",
        "message": "Agent 7.4.0-0 is available for UX20."
    },
    {
        "notification_id": 124,
        "event_time": "2014-04-25 12:22:36.020619",
        "category": "Core",
        "username": "root",
        "system": "Sonja201",
        "message": "Successful login.  "
    },
    {
        "notification_id": 141,
        "event_time": "2014-04-24 16:43:51.745426",
        "category": "Management",
        "username": "System",
        "system": "Sonja201",
        "message": "Agent 7.4.0-0 is available for RRC_AD."
    },
    {
        "notification_id": 141,
        "event_time": "2014-04-24 16:38:15.509319",
        "category": "Management",
        "username": "System",
        "system": "Sonja201",
        "message": "Agent 7.4.0-0 is available for UX25."
    },
    {
        "notification_id": 141,
        "event_time": "2014-04-24 16:37:48.904567",
        "category": "Management",
        "username": "System",
        "system": "Sonja201",
        "message": "Agent 7.4.0-0 is available for UX20."
    },
    {
        "notification_id": 124,
        "event_time": "2014-04-24 16:36:32.269594",
        "category": "Core",
        "username": "root",
        "system": "Sonja201",
        "message": "Successful login.  "
    },
    {
        "notification_id": 124,
        "event_time": "2014-04-22 21:02:44.302353",
        "category": "Core",
        "username": "root",
        "system": "Sonja201",
        "message": "Successful login.  "
    },
    {
        "notification_id": 124,
        "event_time": "2014-04-22 14:16:39.201282",
        "category": "Core",
        "username": "root",
        "system": "Sonja201",
        "message": "Successful login.  "
    },
    {
        "notification_id": 124,
        "event_time": "2014-04-10 23:51:23.599121",
        "category": "Core",
        "username": "root",
        "system": "Sonja201",
        "message": "Successful login.  "
    },
    {
        "notification_id": 124,
        "event_time": "2014-04-10 22:53:53.706073",
        "category": "Core",
        "username": "root",
        "system": "Sonja201",
        "message": "Successful login.  "
    },
    {
        "notification_id": 124,
        "event_time": "2014-04-10 22:00:47.486925",
        "category": "Core",
        "username": "root",
        "system": "Sonja201",
        "message": "Successful login.  "
    },
    {
        "notification_id": 118,
        "event_time": "2014-04-10 21:12:13.733881",
        "category": "Storage",
        "username": "System",
        "system": "Sonja201",
        "message": "Storage allocation for Backup has changed from 137.68 GB to 0.00 GB."
    },
    {
        "notification_id": 118,
        "event_time": "2014-04-10 21:12:13.375146",
        "category": "Storage",
        "username": "System",
        "system": "Sonja201",
        "message": "Storage allocation for Virtual Failover has changed from 0.00 GB to 2.00 GB."
    },
    {
        "notification_id": 118,
        "event_time": "2014-04-10 21:12:12.838303",
        "category": "Storage",
        "username": "System",
        "system": "Sonja201",
        "message": "Storage allocation for Vaulting has changed from 1.00 GB to 0.00 GB."
    },
    {
        "notification_id": 124,
        "event_time": "2014-04-10 21:10:33.706914",
        "category": "Core",
        "username": "root",
        "system": "hyper-v_UEB",
        "message": "Successful login.  "
    }
]

```