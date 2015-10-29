# (POST)/networks/bridge

## Description

Adds the specified adapter card (nic) to the network bridge if it exists.  If a bridge does not already exist, creates a new bridge and attaches the nic to it.

A given system may have at most one bridge interface, with one or more associated adapters, depending on the appliance.

## Request

### Syntax

```
POST /api/networks/bridge/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

## Response

201 Created

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
nic | name of the nic we want to bridge | string | always

## Examples

### Sample Request

```
POST /api/networks/bridge/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

and _data_ object:

```
{
    "nic": "eth1"
}
```


### Sample Response

Successfully added the network card to the bridge _br0_.

HTTP Status: 201 (Created)

Result Object:
```
{
   "result": [
       {
           "id": "br0"
       }
   ]
}

```
