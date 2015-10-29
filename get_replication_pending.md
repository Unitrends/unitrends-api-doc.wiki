# (GET)/replication/pending

## Description

Returns a list of pending replication sources that are awaiting target acceptance of a request to configure replication.  Runs only on the local system (a target).

## Request

### Syntax

```
GET /api/replication/pending
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | :---:
include_rejected | Indicates whether or not the list should include previously rejected replication sources | boolean | No

This API is run on a replication target and returns the systems requesting replication.

### Response

200 success

#### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
request_id | the ID of a pending request from a source to configure replication.  This will an input to |
- | POST/replication/source | int | always
host | hostname of the source | string | always
asset_tag | asset tag of the source appliance | string | always
status | source status: one of | string | always
- | pending - the request has arrived and is waiting for response
- | accepted - the request has been accepted
- | rejected - the request has been rejected (message output will give the reason)
- | failed - the request was accepted, but the configuration failed (message will describe the failure)
message| reason for rejection or failure to configure | string | if status is rejected or failed
created | formatted time-stamp of when the request arrived | string | always
updated | formatted time-stamp of the most recent update to the request (may be same as created) | string | always 
system_id | if the pending source is a managed system, the system id | int | if managed

### Examples

#### Sample Request

```
GET /api/replication/pending
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response

Note: sample response will change and is currently wrong.
```
{
  "pending": [
    {
      "request_id": 11,
      "host": "UF_141",
      "asset_tag": "1dea6057-d160-4d91-94d4-adcd2cf8ddba",
      "status": "rejected",
      "created": 1435449142,
      "updated": 1435449320,
      "message": "This is a test, don't take it personally."
    },
    {
      "request_id": 14,
      "host": "UF_143",
      "asset_tag": "c5f2692d-4e80-41db-9bb3-651d9ec59279",
      "status": "pending",
      "created": 1435864934
    }
  ],
  "timestamp": 1435869147
}


```