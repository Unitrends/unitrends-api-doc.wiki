# (PUT)/archive

## Description

Starts an archive job.

## Request

### Syntax

```
PUT /api/archive/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The user must also specify in an archive profile when starting an archive job:

Index | Value | Type | Required
--- | --- | --- | ---
description | description of the archive job | string | optional, may be ""
target | name of media which is the target of the archive job | string | required
start_date | formatted date/time for which the archive range starts | string | required
end_date | formatted date/time for which the archive range ends | string | required
clients| array of clients to archive | array of ids | one of clients, instances, or localdirs required
instances | array of instances to archive | array of ids | one of clients, instances, or localdirs required
localdirs | pathnames for local system archiving | array of strings | one of clients, instances, or localdirs required
types | backup types in an array, nicely formatted (first-letter capitalized) | array of strings | required if not localdirs
options | array of options for the job | array | required
- | append - append or overwrite the media | boolean, default true
- | purge - purge existing sets if space needed and append is true | boolean, default false
- | compress - compress archives if not already compressed | boolean, default false
- | encrypt - encrypt archives if not already encrypted | boolean, default false
- | deduplicate - deduplicate archives if not already dedup'ed | boolean, default false
- | email_report - include archives in email report | boolean, default false
- | retention_days - days to enforce media retention to avoid accidental override | long, default 0
- | fastseed | boolean, default false

## Response

### Parameters

## Examples

### Sample Request

```
PUT /api/archive/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

data passed in:

{
   <profile>
}
```


### Sample Response

Successfully started an archive job, and the job id is 23.

HTTP Status: 200 (OK)

Result Object:
```
{
   "result": [
       {
           "id": 23,
       }
   ]
}

```