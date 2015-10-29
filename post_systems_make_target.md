# (POST)/systems/make_target

## Description

This API is used to make the local system capable of being a hot backup-copy target. 

It will also change the system role from backup system to cross-vault (backup system and vault).  Furthermore, it establishes the system as an OpenVPN server using the provided settings.

## Related API

[POST /replication/source](post_replication_source)

[GET /replication/pending](get_replication_pending)

[GET /replication/targets](get_replication_targets)

[GET /backup-copy/targets](get_backup_copy_targets)

## Request

### Syntax

```
POST /api/systems/make_target
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Index | Value | Type | Required
--- | --- | --- | ---
network| the network for the OpenVPN server, must end in zero. The default value used to be 172.17.3.0 | string | always (if an OpenVPN server is not already configured for the local system
mask | the subnet mask for configuring OpenVPN clients. The default value is 255.255.255.0. | string | optional
port | port number (default 1194) | long | optional

## Response

### Parameters

## Examples

### Sample Request

```
POST /api/backup-copy/enable_target
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

and data

```
{
     "network": "172.17.3.0"
}

```

### Sample Response

Successful creation of the request, and artifacts being sent to the target.  

HTTP Status: 201 (Created)

Failed system creation will return HTTP Status 500 with a result object with an error message indicating cause of failure and KB link as defined [here](API-Document#result-format).  This API will return back false if the system is already setup as a target.