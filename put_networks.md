# (PUT)/networks/{id}/?sid={sid}

## Description

Modify the network information for the specified adapter/nic.

## Request

### Syntax

```
PUT/api/networks/{id}?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

#### Parameters

The user must specify the nic to be updated by its _id_, e.g., _eth0_.  In addition, the network parameters are passed in an object with the following fields:


Parameter | Description | Type | Required
--- | --- | --- | ---
dns1 | first dns ip address | string | optional, sets only first dns entry
dns2 | second dns ip address | string | optional, sets only second dns entry
dns | ip address array | array of strings | optional, will set all dns addresses
search | domain | comma separated strings | optional
ip | network ip address | string | optional
netmask | network mask | string  | optional
gateway |ip address of gateway | string | optional
auto_restore | used if you want the original settings to be restored after a specified time | boolean | optional
countdown_time | time in seconds before settings will be restored | long | optional,
- | - | - | required if auto_restore is true


        
### Examples

#### Sample Request

```
PUT/api/networks/eth0/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
    "dns1": "10.10.2.4",
    "ip": "10.10.2.104",
    "search": "Unitrends.com, Google.com"
}

```

### Sample Response

HTTP Status: 200 (OK)

Failed network changes will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format).

