# (GET)/clients/target-system/?sid={sid}

## Description

Returns the system client id and name on the target system.

## Related Resources

[(GET)/clients/system](get_clients_system)

## Request

### Syntax

```
GET /api/clients/target-system
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | :---:
?sid={sid} | The system ID for the system for which we want to get target system's client details| long | No


## Response

### Parameters

Returns a 'system_client' array and 'target_name' which contains:

Index | Value | Type | Returned
--- | --- | --- | ---
id | system client id | long | always
name | system client name | string | always

## Examples

### Sample Request

```
GET api/clients/target-system
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```
[
    {
         "system_client":
             {
                 "id":1,
                 "name":"Akshitha101"
             },
         "target_name": "Target1"
     }
]
```