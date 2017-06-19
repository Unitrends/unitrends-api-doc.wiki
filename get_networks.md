# (GET)/networks/?sid={sid}

## Description

Returns information about each of the network adapters and network on the appliance.

## Request

### Syntax

```
GET /api/networks/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

#### Parameters

#### Response

The network properties returned are listed in the table below:


Parameter | Description | Type | Returned
--- | --- | --- | ---
name | nic name, e.g., eth0 | string | always
ip | network ip address | string | always
netmask | network mask | string  | always
gateway |ip address of gateway | string | always
dns1 | first dns ip address | string | always, null if not set
dns2 | second dns ip address | string | always, null if not set
dns | dns address array | array of strings | always, empty if not set
search | domain | comma separated strings | always, empty string if not set
link | status of link | boolean | always
mac | mac address of network | string | always
duplex | duplex of link | string | always, null if not available


        
### Examples

#### Sample Request

```
GET /api/networks/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324


{
    "networks": [
        {
            "boot": true,
            "dns": [
                "192.168.100.1"
            ],
            "dns1": "192.168.100.1",
            "dns2": null,
            "duplex": null,
            "gateway": "192.168.100.1",
            "id": "eth0",
            "ip": "192.168.100.201",
            "link": true,
            "mac": "00:15:5D:68:9C:D0",
            "name": "eth0",
            "netmask": "255.255.255.0",
            "search": "mydomain.com",
            "speed": null
        }
    ],
    "timestamp": 1457530652
}


```

### Sample Response

HTTP Status: 200 (OK)

Failure to get the network information will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format).
