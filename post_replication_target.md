# (POST)/replication/target

## Description

This API is used to initiate a request that replication be configured to a specified target.

When invoked, a background process will gather and send all required information, to the target, which is specified by the user using a resolvable hostname or IP address.  This information includes:

* the secure tunnel certificate request,
* the source system's asset tag and other identifying information,
* the source system's hostname.

The hostname of each replicating source must be unique on the target.  By convention, the source's hostname should be changed to add the system asset tag so that uniqueness will be guaranteed.

The requester (source) enters a "pending" state once the configuration is started. In the background, a process is initiated on the source that polls the potential target for the answer to the replication request and artifacts required to complete the replication.

Replication configuration is marked "complete" once the target accepts the request using the [(POST)/replication/source](post_replication_source) API.  The polling process will detect when the target accepts (or rejects the request) without user intervention.  If the request has been accepted, the last step in OpenVPN configuration and replication configuration on the source is done automatically.

This process assumes that prior to the source calling the API to start configuration, these pre-requisites have been met:

* the target has been configured as a secure tunnel server,
* the source's hostname must be unique from the point-of-view of the target,
* the target administrator has provided to the source the resolvable hostname to be used.
* the target responds to ping requests
* the target can accept https requests
* the target's SSL certification must match the name used by the source to communicate.
* the target's SSL certificate has been signed by a known certificate authority.

## Related API

[POST /replication/source](post_replication_source)

[GET /replication/pending](get_replication_pending)

[GET /replication/targets](get_replication_targets)

[GET /backup-copy/targets](get_backup_copy_targets)

## Request

### Syntax

```
POST /api/replication/target
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Index | Value | Type | Required
--- | --- | --- | ---
type | the type of target | string | always
 - | "appliance" or "Unitrends_cloud" | - | -
target| resolvable hostname of target | string | only if type is "appliance" 
ip | ip address of target if needed in /etc/hosts | string | optional (only allowed if "target" is present)
- | either the target must be in DNS and resolvable, or in the hosts file already if not provided | -
auth_code | an authentication code for the Unitrends Cloud to verify the pre-approval process | string | only if type is "Unitrends_cloud" 
system_id | the system id of the source system (must either be the local system or a managed system) | int | optional (defaults to the local system)
insecure | true (1) means don't use SSL verifaction of host and peer (eliminates the need for signed apache SSL certificates).  This optiion should only be used if the source and target are not sending configuration information across a public network.  It is false by default, and disallowed for Unitrends Cloud | int (1 for true, 0 for false) | optional (defaults to false)

## Response

### Parameters

## Examples

### Sample Request

```
POST /api/replication/target
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

and data

```
{
"auth_code":"UkVTVF9BUElfVUVCXjE5Mi4xNjguNDAuMjIyXjQ0M15mNjRlYTM2MzliMDczOTRlZGY2NThkNTkyNTAwM2ExMV4=",
"type": "Unitrends_cloud"
}

```

### Sample Response

Successful creation of the request, and artifacts being sent to the target.

HTTP Status: 201 (Created)

Failed system creation will return HTTP Status 500 with a result object with an error message indicating cause of failure and KB link as defined [here](API-Document#result-format)