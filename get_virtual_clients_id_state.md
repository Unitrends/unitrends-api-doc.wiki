# (GET)/virtual_clients/{id}/state

## Description

Gets the current state of the WIR virtual client.

## Request

### Syntax

```
GET /api/virtual_clients/{id}/state/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
?sid={sid} | return only the virtual client on system id {sid} | GET /api/virtual_clients/3/state/?sid=1

## Response

200 success

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
current_state | current state of VM | string | always
pending_state | next state, if defined | long | if set
valid | indicates if automatic restores can continue to perform | boolean | always
disabled | when set, automatic restores are disabled | boolean | always

## Example

### Sample Request

```
GET /api/virtual_clients/3/state
GET /api/virtual_clients/3/state/?sid=1
GET /api/virtual_clients/3.wir/state/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

```
{
    "current_state": "audit",
    "pending_state": "live",
    "valid": true,
    "disabled": false,
    "timestamp": 1416919956
}



```