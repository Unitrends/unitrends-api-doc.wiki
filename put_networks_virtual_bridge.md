# (PUT)/networks/virtual_bridge

## Description

Updates the specified virtual bridge network parameters.  The virtual bridge network is used on an appliance as the network WIR VMs use to keep up-to-date as Windows backups land.

## Request

### Syntax

```
PUT /api/network/virtual_network/?sid=4
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

None.

/?sid={sid} - set the virtual bridge network configuration for the specified system.

The API accepts in the _data_ an object with the bridge parameters to update.

Index | Value | Type | Required
--- | --- | --- | ---
network | IP address of the network | string | optional
netmask | netmask of the bridge network | string | optional
gateway | gateway of the bridge network | string | optional
dhcp_range | range of dhcp addresses available for VMs on the virtual bridge network | string | optional

## Response

200 success

### Parameters


## Examples

### Sample Request

```
PUT /api/network/virtual_bridge/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

and data

```
{
  "network": "192.168.49.0"
}

```

### Sample Response

HTTP Status: 200 (OK)

Failed network bridge changes will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)