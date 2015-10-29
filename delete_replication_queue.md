# (DELETE)/replication/queue

## Description

This API allows a user to delete a single backup from the queue.  Deletion of this backup, may trigger other backups to be deleted (backups that depend on this backup, e.g., incremental backups that depend on a full backup), so please use this API with care.

This DELETE API does not do any additional processing, such as trying to re-add the item to the end of the queue.  For queue manipulation, use [PUT /replication/queue](put_replication_queue)

## Request

### Syntax

```
DELETE /api/replication/queue/{id}/?sid={sid}&target={target}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type |  Required
--- | --- | ---
id | The ID of the backup we want to delete | long | required
target | the target for this backup | string | optional, if no target given, all targets for this backup will be removed
sid | The system id of the backup in question | long | required

### Response

Status code, Status string

#### Parameters


### Examples

#### Sample Request

```
DELETE /api/replication/queue/3420/?sid=2&target=mycloud
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response

```
200 Success
```

Failed removal of this backup from the queue will return HTTP Status 500 with a result object with an error message and KB link.
