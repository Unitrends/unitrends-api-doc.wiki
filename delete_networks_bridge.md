# (DELETE)/networks/bridge/{nic}

## Description

Deletes the specified nic from the system bridge.  If this is the last network connected to the bridge, the bridge is also deleted.

## Request

### Syntax

```
DELETE /api/networks/bridge/{nic}/?sid={sid}&bridge={bridge}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

&sid={sid} - system id of the system on which we want to remove the nic

&bridge - name of the bridge, e.g., "br0"

{nic} - name of the nic, e.g., "eth1"

## Response

200 (OK)

### Parameters

## Examples

### Sample Request

```
DELETE /api/networks/delete/eth0/?sid=1&bridge=br0
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324


```

### Sample Response

HTTP Status: 200 (OK)

Failed nic deletion from a bridge will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
