# (GET)/reports/replication/activity _or_ (GET)/reports/replication_activity

## Description

Returns a view of replication activity over the specified time period, typically this report is generated on a daily basis by the system and returned by this call as html.  The report includes a list of the successful replications over that time, the number of active replications, and the replications that are waiting in the queue.

## Request

### Syntax

```
GET /api/reports/replication/activity/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

None.

### Response

200 success

#### Parameters

This API will return the pre-existing html data of a report that is generated daily by the replicating system.

### Example

#### Sample Request

```
GET /api/reports/replication/activity/?sid=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response


```
{
    "html": "html output of report (in a string) that should be displayed to the user in a separate browser window"
}


```
