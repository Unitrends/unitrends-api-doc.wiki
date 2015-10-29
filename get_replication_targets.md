# (GET)/replication/targets

## Description

Run on a source and returns the list of replication targets for the systems as specified by the system ID.  The targets' resolvable host names and status of replication to that target are returned.  If the source is not replicating, an empty array of targets is returned.

_While this API is defined to allow multiple targets, only one target per source is supported at this time._

## Request

### Syntax

```
GET /api/replication/targets/?sid={sid}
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
- | host - resolvable hostname of target | string | always
- | created - date and time that the request to replicate was created | nicely formatted date | always
- | updated - date and time that the request to replicate was last updated | nicely formatted date | always
- | status - status of replication configuration, one of | string | always
- | ......pending, accepted, rejected, failed, complete |
- | message - any status messages to be displayed | string | always, may be ""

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
    "targets": [
        {
            "name": "UEB-2",
            "id": 1,
            "targets": [
                {
                    "host": "CentOS6-UEB",
                    "status": "failure",
                    "message": "OpenVPN failure message and indicating actions to take to fix",
                    "created": "July 14, 2015, 08:02 am",
                    "updated": "July 14, 2015, 10:02 am"
                },
                {
                    "host": "Unitrends-Cloud",
                    "status": "pending",
                    "message": "Waiting on target.  Replication request initiated at Oct 20, 2014 at 9:30 am EDT.",
                    "created": "July 08, 2015, 10:04 am",
                    "updated": "July 08, 2015, 11:04 am"
                }
            ]
        }
    ]
}

```