# (GET)/clients/agent-check

## Description

Checks the agent version status of all clients or of the client specified by its id.  It returns the current client version as well as a status indicating an update is available or not.

Note:  this is a candidate for a look-aside table as the API execution requires it to reach out to each registered physical client.

## Request

### Syntax

```
GET /api/clients/agent-check
GET /api/clients/agent-check/?sid={sid}
GET /api/clients/agent-check/?sid={sid}&cid={cid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | :---:
sid={sid} | The system ID for the system for which we want to get clients agent status | long | optional
cid={cid} | The client ID for which we want to get agent status | long | optional

## Response

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
id | client id | long | always
name | client name | string | always
address | ip address or resolvable hostname associated with this client | string | always
version | agent version installed on the client | string | always
update_available | an indicator as to whether an update is available for this client | boolean | always

## Examples

### Sample Request

```
GET api/clients/agent-check/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```
{
    "clients": [
        {
            "address": "192.168.233.72",
            "id": 3,
            "name": "win2003",
            "update_available": false,
            "version": "8.0.0"
        },
        {
            "address": "192.168.233.14",
            "id": 4,
            "name": "lisa-dev",
            "update_available": true,
            "version": "7.5.0"
        }
    ]
}

```