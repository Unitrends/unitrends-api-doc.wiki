# (GET)/reports/backup/legal_hold _or_ (GET)/reports/legal_hold

## Description

Returns a list of backups which are legally held.

## Request

### Syntax

```
GET /api/reports/backup/legal_hold/?sid={sid}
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
id | Backup id | long | optional
client_name | name of client  | string | always
app_name | application name | string | always
instance_name | Name of instance or server name | string | always, empty string if not defined
database_name | Name of database, storage group, or VM | string | always, empty string if not defined
system_name | name of system/appliance on which backup is associated  | string | always
type | backup type, nicely formatted | string | always
 - | for Exchange,  e.g., "Full" instead of "Exchange Full" |
 - | for VMware, e.g., "Full" instead of "VMware Full" |
 - | for file-level, "Full" instead of "Master" |
start_date | formatted start date  | string | always
hold_end_date | formatted end date of hold or "Never" if held forever | string | always
hold_days | Days of legal hold or -1 if forever | long | always
size | Size of backup in MB | long | always

### Example

#### Sample Request

```
GET /api/reports/backup/legal_hold/?sid=4
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response

```

{
  "count": 2,
  "total": 2,
  "start": 1,
  "data": [
    {
      "id": 446,
      "app_name": "",
      "client_name": "",
      "database_name": "",
      "instance_name": "",
      "system_name": "VMware_UEB",
      "type": "System Metadata",
      "size": 0,
      "start_date": "Oct 28, 2014 9:32 am",
      "hold_end_date": "Dec 11, 2014 5:59 am",
      "hold_days": 0
    },
    {
      "id": 446,
      "app_name": "UCS Service Profile",
      "client_name": "AndrewUCS",
      "database_name": "Profiles, Templates and Policies",
      "instance_name": "Profiles, Templates and Policies",
      "system_name": "REST_API_UEB",
      "type": "UCS Service Profile Full",
      "size": 1,
      "start_date": "Oct 28, 2014 9:32 am",
      "hold_end_date": "Dec 11, 2014 5:59 am",
      "hold_days": 0
    }
  ],
  "timestamp": 1418054771
}



```
