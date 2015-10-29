# (GET)/virtual_clients/candidates

## Description

Returns the list of clients for which virtual_clients may be created.

## Request

### Syntax

```
GET /api/virtual_clients/candidates/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
&sid=<sid> | return candidates array for specified system id only | GET /api/virtual_clients/candidates/?sid=1

## Response

200 success

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
system_id | system id | long | always
system_name | system name | string | always
candidates | array of client candidates | array | always, may be empty

The candidates array is defined as follows:

Index | Value | Type | Returned
--- | --- | --- | ---
client_id | client id | long | always
client_name | client name | string | always
client_os_id | OS ID of client | long | always
client_os | OS of the client | string | always
backup_id | Backup ID | long | if exists
virtual_id | virtual client ID | long | if exists
grandclient | is the client a direct-attached client (false) or replicated (true) | boolean | always

## Examples

### Sample Request

```
GET /api/virtual_clients/candidates
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```

{
    "data": [
        {
            "system_id": 5,
            "system_name": "UEB-2"
        },
        {
            "candidates": [
                {
                    "client_id": 4,
                    "client_name": "lisa-dev",
                    "client_os_id": 36,
                    "client_os": "Windows 2008 R2" 
                    "grandclient": false
                },
                {
                    "backup_id": 1288,
                    "client_id": 5,
                    "client_name": "win2003",
                    "client_os_id": 31,
                    "client_os": "Windows 2003"
                    "grandclient": false
                }
            ]
        }
    ],
    "timestamp": 1416924316
}


```
