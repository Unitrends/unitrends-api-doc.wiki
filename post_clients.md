# (POST)/clients

## Description

Adds a client or host to the specified system.

## Request

### Syntax

```
POST /api/clients/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
system_id | The system ID for the system on which we want to add a client| long | yes
os_type | System/OS type, a value from a list of supported types | string | yes
- | VMware - a VMware host |
- | Hyper-V - a Hyper-V host |
- | Xen - a Xen host |
- | Windows - Windows server |
- | Cisco UCS Manager |
- | NAS NDMP Client |
- | All other OS - everything else |
name | client name | string | always
priority | priority | long | optional
is_enabled | Indicates whether client is enabled | boolean | always
is_synchable | Indicates whether client is synchable | boolean | always
is_encrypted | Indicates whether client is encrypted | boolean | always
use_ssl | Indicates whether client uses SSL to communicate to the appliance or not | boolean | always
- | (only displayed byUI if master.ini setting UseSSL in Configuration Options is "Yes" or "yes")
install_agent | install the agent before registering the client | always
 - | default: false |
is_auth_enabled | Indicates whether client is authenticated (default: false) | always
 - | must be true if install_agent is true |
host_info | create this entry in the hosts file | array | no
- | ip | string | unique IP address | required
- | long_name | string | FQDN | optional
- | aliases | array of strings | names of aliases | optional
credential_id | credential to associate with client | long | optional
credentials| create this credential entry | array | optional
- | username| string | unique IP address | required
- | password | string | FQDN | optional
- | domain | array of strings | names of aliases | optional
- | display_name | array of strings | names of aliases | optional
- | is_default | boolean | names of aliases | required
defaultschedule | create default schedule when adding client | boolean| optional
port | Remote port only required for NAS NDMP client. | long | optional

## Response

### Parameters

## Examples

### Sample Request

```
POST /api/clients/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```
and data
```
{
                    "os_type": "NAS NDMP Client",
                    "name" : "NetApp",
                    "priority" : 300,
                    "is_enabled" : true,
                    "is_synchable" : false,
                    "is_encrypted": false,
                    "is_auth_enabled": true,
                    "use_ssl" : false,
                    "defaultschedule" : true,
                    "port" : 10000,
                    "host_info":{
                        "ip": "192.168.134.94",
                        "aliases": {
                            }
                        },
                    "credentials":  {
                             "username":"root",
                             "password":"my-password",
                             "domain":"",
                     }                         
 }
```

### Sample Response

Successful creation of the new client, and its id is 3:

HTTP Status: 201 (Created)

Result Object:
```
{
   "result": [
       {
           "id": 3
       }
   ]
}

```

Failed client creation will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)