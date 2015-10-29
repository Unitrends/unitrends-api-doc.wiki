# (POST)/updates

## Description

Starts the update process of all systems or the selected system, returning to the user a notification of successful start or a failure if the update could not be started.

Once the update has been started, the _version_status_ field in [(GET)/systems](get_systems) will return the status as _update_in_progress_, and the [(GET)/updates/status](get_updates_status) API will return a progress message.

## Request

### Syntax

```
POST /api/updates
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | :---:
?sid={sid} | The system ID for the system for which we want to start updates | long | No


## Response

### Parameters

## Examples

### Sample Request

```
POST /api/updates
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


Successful initiation of installation of updates:

HTTP Status: 201 (Created)

Result Object:
```
{
   "result": [
       {
           "message": "updates successfully started."
       }
   ]
}

```

Failed update initiation will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
