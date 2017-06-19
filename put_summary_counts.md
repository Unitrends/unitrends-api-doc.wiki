# (PUT)/summary/counts

## Description

Refresh the call to the get summary counts if the time of last update is older than the time passed

## Request

### Syntax

```
PUT api/summary/counts
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```


#### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
time_updated | time that UI has of the last update | string (date and time) | optional
sid | system ID | int | optional


### Response

200(OK) success

### Examples

#### Sample Request

```
PUT api/summary/counts/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

```
{
    "time_updated": "11/23/2015 10:04:00 pm"
}

```
