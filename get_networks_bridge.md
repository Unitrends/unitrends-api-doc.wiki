# (GET)/networks/bridge

## Description

If the network is bridged, returns the name of the bridge interface along with any network adapters (nics) that are tied to this bridge.  If no bridge is present, the bridge and accompanying adapter list are empty.

A given system may have at most one bridge interface, with one or more associated adapters, depending on the appliance.

## Request

### Syntax

```
GET /api/networks/bridge/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
/{id}| return only the virtual bridge network specified by id | GET /api/networks/virtual_bridge/?sid=1

### Response

200 success

#### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
bridge | name of the bridge | string | always, may be ""
nics| array of nics tied to this bridge | array of strings | always, may be empty

### Examples

#### Sample Request

```
GET /api/networks/bridge/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response


```

{
    "bridge": "br0",
    "nics": [
           "eth1",
           "eth2"
    ]
}

```
