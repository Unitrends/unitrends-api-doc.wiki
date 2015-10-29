# (PUT)/backups/hold/backup_id/days_to_hold/?sid={sid}

## Description

Places specified backup on legal hold.  The user must specify a particular system on which the backup is located, as well as the number of days the backup should be held.  Entering -1 will hold the backup forever.  

Backups on legal hold will not be deleted to make room for new backups.

## Request

### Syntax

```
PUT /api/backups/hold/755/10/?sid=5
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters


## Response

200 OK

### Parameters


## Examples

### Sample Request

```
PUT /api/backups/hold/755/10/?sid=5
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```


```