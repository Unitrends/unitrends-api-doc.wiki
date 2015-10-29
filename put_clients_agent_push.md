# (PUT)/clients/agent-push

## Description

Pushes and updates an agent on the specified client or clients.  The user must specify a list of client IDs and credential IDs (if credentials are not already associated with this client).  Please see [the Credentials resource](Credentials) for more information regarding the credentials management.

## Request

### Syntax

```
PUT /api/clients/agent-push
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

One or more client agents may be updated with one request.  Each agent to be pushed must be specified as follows:

Name | Description | Type | Required
--- | --- | --- | ---
system_id  | The system ID for the system on which we want to update agents | long | required
client_id | The client ID for the client being updated | long | required
credential_id | id of the credentials that will be used to perform the agent installation | long | optional

## Response

The response will be an array of status messages of each client and whether or not the agent push update was successful or not.

### Parameters

## Examples

### Sample Request

```
PUT /api/clients/agent-push
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```
```
{
    "clients": [
        {
            "client_id": 3,
            "system_id": 1,
            "credential_id": 2
        },
        {
            "client_id" 4,
            "system_id": 1
        }
    ]
}

```

### Sample Response

The status of each client's agent push is returned.

HTTP Status: 200 (OK), successful or partial success.  If any agents fail, the message returned with result object as defined below.

```
{
   "result": [
         {
             "client": "Win7",
             "message": "192.168.233.72: Failed: Credentials do not have admin privilege"
         },
         {
             "client": "sql_client",
             "message": "Update successful"
         }
   ]
}
```

If the operation fails altogether, status 500 is returned with an overall failure message.
