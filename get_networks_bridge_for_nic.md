# (GET)/networks/bridge/{nic}

## Description

Given a specific name of a network adapter (nic) on a specified system, return the name of the bridge for this nic.  If the nic is not associated with a bridge, the bridge name will be empty.

## Request

### Syntax

```
GET /api/networks/bridge/{nic}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Filters:

Filter | Description | Example
---- | ---- | ----
nic | return the bridge information for this nic | GET /api/networks/bridge/eth1

### Response

200 success

#### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
bridge | name of the bridge | string | always, may be ""

### Examples

#### Sample Request

```
GET /api/networks/bridge/eth1/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response

```

{
    "bridge": "br0"
}

```

#### Sample Request

```
GET /api/networks/bridge/eth2/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response

```

{
    "bridge": ""
}

```

