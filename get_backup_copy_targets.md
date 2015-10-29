# (GET)/backup-copy/targets

## Description

Run on a source, returns the list of backup copy targets to another Unitrends appliance or the cloud (replication) or to a 3rd party cloud (cloud archiving). This API brings together this information into a unified view.


## Request

### Syntax

```
GET /api/backup-copy/targets/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters


### Response

200 success

#### Parameters

#### Parameters

An array of objects, where each item is a system followed by a list of targets to which it is replicating. 

Index | Value | Type | Returned
--- | --- | --- | ---
name | name of the system for which we are returning targets | string | always
id | id of the system for which we are returning targets | long | always
targets | array of targets for this system, properties below | array | always, may be empty
- | name | name of the backup copy target | string | always
- | - | if managed cloud or an appliance, the resolvable hostname of the target |
- | - | if a third party/passive cloud target, the name of the storage |
- | status | the status of the target | string | always
- | - | if managed cloud or an appliance, status of the request, e.g., pending, rejected, failed, online, offline
- | - | if cloud storage, status of the storage, e.g., online, offline
- | type | the type of target | string | always
- | - | "cloud_storage" or "appliance" or "Unitrends_cloud"
- | gb_size| the total size available for copied data, in GB| long | if applicable
- | gb_free| the free space available for backup copies in GB| long | if applicable
- | max_size | the storage threshold for backup copies in GB | long | if applicable
- | message - any status messages to be displayed | string | always, may be ""
- | created | if a request is pending, the date on which it was created | string | always, may be ""
- | updated| if a request is pending, the date on which it was updated| string | always, may be ""

### Examples

#### Sample Request

```
GET /api/replication/targets/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response
```
{
    "data": [
        {
            "name": "UEB-2",
            "id": 1,
            "targets": [
                {
                    "name": "CentOS6-UEB",
                    "status": "failed",
                    "type": "appliance",
                    "message": "Failure message, indicating actions to take to fix",
                    "created": "July 08, 2015, 10:04 am",
                    "updated": "July 08, 2015, 11:04 am"
                },
                {
                    "name": "Unitrends-Cloud",
                    "status": "pending",
                    "type": "Unitrends_cloud",
                    "message": "Waiting on target.  Replication request initiated at Oct 20, 2014 at 9:30 am EDT.",
                    "created": "July 08, 2015, 10:04 am",
                    "updated": "July 08, 2015, 11:04 am"
                },
                {
                    "name": "Cloud_Storage",
                    "status": "online",
                    "type": "storage",
                    "message": "",
                    "gb_size": 1024,
                    "gb_free": 420,
                    "max_size": 768
                }
            ]
        }
    ]
}

```