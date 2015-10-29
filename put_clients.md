# (PUT)/clients

## Description

Updates a client on the system.

## Request

### Syntax

```
PUT /api/clients/{clientID}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The client ID and the systemID of the client we want to update must be specified in the URL.  In addition, the following object fields may be passed in:

Name | Description | Type | Required
--- | --- | --- | ---
name | client name | string | optional
priority | priority | long | optional
is_enabled | Indicates whether client is enabled | boolean | optional
is_synchable | Indicates whether client is synchable | boolean | optional
is_encrypted | Indicates whether client is encrypted | boolean | optional
use_ssl | Indicates whether client uses SSL to communicate to the appliance or not | boolean | optional
- | (only displayed byUI if master.ini setting UseSSL in Configuration Options is "Yes" or "yes")
credential_id | credential to associate with client | long | optional
no_credentials | disassociated this client from a credential | boolean | optional
 | should not be true if credential_id is specified |
applications | client's application visibility | array | optional
host_info | Array of host info containing "ip", "name", "long_name" and "aliases" parameters | array | optional
credentials | Array of credential info containing "username", "password", "is_default", "display_name" and "domain" | array | optional

The applications array information is defined as follows:

Name | Description | Type
-- | -- | --
name | name of application | string
- | e.g., "VMware", "Exchange 2010", "Hyper-V 2012" |
visible | visibility of application | boolean

### Parameters for Vcenter/ESX Server Client

Name | Description | Type | Required
--- | --- | --- | ---
host_info | Array consisting IP address parameter - "ip" of VMware host | Array | optional
credentials | Array consisting of Name of login user as "username" parameter and "password" parameter for corresponding username | Array| optional

## Response

### Parameters

## Examples

### Sample Request

```
PUT /api/clients/12/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
{
   "name": "newName",
   "priority": 200,
   "host_info":{
            "ip": "192.168.134.94"        
              },
    "credentials":{
             "username":"root",
             "password":"my-password"
             }
}
```

### Sample Response

HTTP Status: 200 (OK)

### Sample Request for Vcenter/ESX client

```
PUT /api/clients/49434d53-0200-909a-2500-9a902500e3ce/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
{
   "host_info":{
            "ip": "192.168.134.94"        
              },
   "credentials":{
             "username":"root",
             "password":"my-password"
             }
}
```

### Sample Response

HTTP Status: 200 (OK)


Failed client modification will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)