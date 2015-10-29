# (GET)/reports/system/update_history _or_ (GET)/reports/update_history

## Description

Returns a history of updates for the selected system (or all managed systems, if no sid is provided).

## Request

### Syntax

```
GET /api/reports/system/update_history/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters are as described in the overall reports API, [here](get_reports).

### Response

200 success

#### Parameters
Index | Value | Type | Returned
--- | --- | --- | ---
start_date | formatted start date and time | string | always
end_date | formatted end date and time | string | always
system_name | name of system being upgraded | string | always
version_from | upgrading from this version | string | always
version_to | upgraded to this version | string | always
status | Status of upgrade | string | always
 - | "Success" | |
 - | "Warning" | |
 - | "Failure" | |
 - | "Running" | |
error_count | number of errors that occurred during the update | long | always
message | messages to be displayed to the user | array of strings | always, empty if no messages


### Example

#### Sample Request

```
GET /api/reports/system/update_history/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response


```

{
  "count": 4,
  "total": 4,
  "start": 1,
  "data": [
    {
      "start_date": "12\/03\/2014 02:02:43 pm",
      "end_date": "12\/31\/1969 07:00:00 pm",
      "system_name": "REST_API_UEB",
      "version_from": "",
      "version_to": "9.0",
      "status": "Failure",
      "error_count": 1,
      "messages": [
        "ERROR: Could not get license information."
      ]
    },
    {
      "start_date": "12\/04\/2014 01:26:06 pm",
      "end_date": "12\/04\/2014 01:26:58 pm",
      "system_name": "REST_API_UEB",
      "version_from": "9.0.0-0.201412030547.CentOS6",
      "version_to": "9.0.0-0.2014120404.CentOS6",
      "status": "Success",
      "error_count": 0,
      "messages": [
        
      ]
    },
    {
      "start_date": "12\/08\/2014 09:46:23 am",
      "end_date": "12\/08\/2014 09:48:20 am",
      "system_name": "REST_API_UEB",
      "version_from": "9.0.0-0.2014120404.CentOS6",
      "version_to": "9.0.0-0.2014120804.CentOS6",
      "status": "Success",
      "error_count": 0,
      "messages": [
        
      ]
    },
    {
      "start_date": "12\/09\/2014 02:18:11 pm",
      "end_date": "12\/09\/2014 02:18:47 pm",
      "system_name": "REST_API_UEB",
      "version_from": "9.0.0-0.2014120804.CentOS6",
      "version_to": "9.0.0-0.2014120904.CentOS6",
      "status": "Success",
      "error_count": 0,
      "messages": [
        
      ]
    }
  ],
  "timestamp": 1418252722
}


```
