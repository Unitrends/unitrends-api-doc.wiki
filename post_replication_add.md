# (POST)/replication/add

## Description

Manually adds a backup to the backup copy (hot) queue.  Only full backups are eligible.

## Request

### Syntax

```
POST /api/replication/add/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Index | Value | Type | Required
--- | --- | --- | ---
backup_id | backup id of the full backup to be added to the backup copy(hot) queue | long | yes

### Response

201 created


### Examples

#### Sample Request

```
POST /api/replication/add/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```
and data

```
{
     "backup_id": "242",
     
}

```

### Sample Response

HTTP Status: 201 (Created)