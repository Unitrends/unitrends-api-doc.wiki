# (GET)/credentials

## Description

Get list of credentials defined on the specified system.  If no system is specified, credentials for the local system are retrieved.  Note that due to security reasons, the passwords are never returned to the caller.

## Request

### Syntax

```
GET /api/credentials/?sid={sid}
GET /api/credentials/{id}
GET /api/credentials
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
/{id}| return only the credential specified by id | GET /api/credentials/60
&sid=<sid> | return credentials for specified system id only | GET /api/credentials/?sid=1

## Response

200 success

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
credential_id | credential ID | int | always
username | credential username | string | always
domain | domain for this credential | string | if defined
display_name | display name associated with credential | string | if defined
is_default | the default credential or not | boolean | always
clients | array if credential is associated with clients | array | only if a client association exists
instances | array if credential is associated with instances | array | only if an instance association exists
applications | array if credential is associated with applications | array | only if an application association exists
psa | array if credential is associated with a psa tool | array | only if a psa association exists
forum | array if credential is associate with a forum user | array | only if a forum association exists

The _clients_ sub-array contains the following fields:

Index | Value | Type | Returned
--- | --- | --- | --
client_id | id of client | long | always
client_name | name of client | string | always

The _instances_ sub-array contains the following fields:

Index | Value | Type | Returned
--- | --- | --- | --
instance_id | id of instance | long | always
instance_name | name of instance, may be pipe-separated | string | always
app_id | the id of the application associated with this instance | long | always
app_name | the name of the application for this instance | string | always

The _applications_ sub-array contains the following fields:

Index | Value | Type | Returned
--- | --- | --- | --
client_id | id of client | long | always
client_name | name of client | string | always
app_id | the id of the application associated with this client | long | always
app_name | the name of the application for this client | string | always

The _psa_ sub-array contains the following fields:

Index | Value | Type | Returned
--- | --- | --- | --
psa_id | id of PSA tool configuration using this credential | long | always
psa_tool_name | name of PSA tool | string | always

The _forum_ sub-array contains the following fields:

Index | Value | Type | Returned
--- | --- | --- | --
user_id | id of user associated with this credential | long | always
username | name of user associate with this credential | string | always

## Examples

### Sample Request

```
GET /api/credentials
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```

{
    "data": [
        {
            "credential_id": 1,
            "display_name": "Admin",
            "is_default": false,
            "username": "Administrator",
            "clients": [
                {
                    "client_id": 9,
                    "client_name": "win2012"
                }
            ]
        },
        {
            "credential_id": 2,
            "display_name": "vmware-regular",
            "is_default": false,
            "username": "root",
            "instances": [
                {
                    "app_id": 40,
                    "app_name": "VMware",
                    "instance_id": 8,
                    "instance_name": "vCenter-lmc|win7-lmc-rdr-src"
                }
            ]
        }
    ],
    "timestamp": 1419953237
}


```
