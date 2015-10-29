# (GET)/systems/target_configuration

## Description

This API is used to check to the configuration of the local system as a hot backup-copy target. 

It basically returns whether or not [POST /systems/make_target](post_systems_make_target) has been run, and if so, what the inputs were.

## Related API

[POST /systems/make_target](post_systems_make_target)

## Request

### Syntax

```
GET /api/systems/target_configuration
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

## Response

### Parameters

Index | Value | Type | Required
--- | --- | --- | ---
is_configured | whether or not [POST /systems/make_target](post_systems_make_target) has been run successfully on this local system | boolean | always
network| the network for the OpenVPN server | string | always if is_configured is true, never if is_configured is false
mask | the subnet mask for configuring OpenVPN clients | string | always if is_configured is true, never if is_configured is false
port | port number | long | always if is_configured is true, never if is_configured is false

## Examples

### Sample Request

```
GET /api/systems/target_configuration
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

```
{
  "data": {
    "network": "172.17.3.0",
    "mask": "255.255.255.0",
    "port": 1194,
    "is_configured": true
  },
  "timestamp": 1438292640
}

```

or 

```
{
  "data": {
    "is_configured": false
  },
  "timestamp": 1438292745
}

```