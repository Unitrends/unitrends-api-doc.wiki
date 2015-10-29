# (GET)/clients/filtered

## Description

Returns the list of clients given the filters provided.  The client information returned is a subset of the information returned by [(GET)/clients](get_clients) and is typically used when the user needs a quick list of clients and IDs that match certain criteria, such as the same OS, the same applications, etc.

## Request

### Syntax

```
GET /api/clients/filtered
GET /api/clients/filtered/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | :---:
?sid={sid} | The system ID for the system for which we want to get clients| long | No
os_id | return clients that match the provided os_id | long | No
 - | OS ids are listed on this page: [(GET)/clients](get_clients)
os_family | return clients that match the provided os_family, e.g., "Windows" | string | No
app_id | return clients that match the provided app_id | long | No
app_type | return clients that match the provided app_type, e.g., "SQL" | string | No
all_apps | return all apps for the clients | boolean | No
showSystemClient | include the system client in the results | Boolean | No


## Response

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
client_id | client id | long | always
client_name | client name | string | always
os_type | Operating system type string | string | always
application | array of applications for this client | array | always (may be empty)
system_id | id of appliance on which client is located | long | always
system_name | name of appliance on which client is located | string | always
## Examples

### Sample Request

```
GET api/clients/filtered/?sid=1&os_family=Windows
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```
{
    "data": [
        {
            "applications": [],
            "client_id": 22,
            "client_name": "win20122",
            "os_type": "Windows 2012 R2",
            "system_id": 1,
            "system_name": "myUEB11"
        },
        {
            "applications": [],
            "client_id": 47,
            "client_name": "Win2008Exch2010",
            "os_type": "Windows 2008 R2",
            "system_id": 1,
            "system_name": "myUEB11"
        },
        {
            "applications": [],
            "client_id": 48,
            "client_name": "oracle-server",
            "os_type": "Windows 8.1",
            "system_id": 1,
            "system_name": "myUEB11"
        }
    ],
    "timestamp": 1443608682
}

```