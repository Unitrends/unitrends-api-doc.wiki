# (GET)/reports/backup/protection_summary

## Description

Returns a summary of the protection of all instances on the system, in terms of backup, archival, and replication.  Includes a list of known instances that are not protected.

## Request

### Syntax

```
GET /api/reports/backup/summary/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters are as described in the overall reports API, [here](get_reports).

### Response

200 success

### Example1

#### Sample Request

```
GET /api/reports/backup/summary/start_date=09/05/2014&end_date=09/08/2014
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response


```

{
JSON object data here.
}


```
