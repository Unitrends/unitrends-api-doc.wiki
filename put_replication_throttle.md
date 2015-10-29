# (PUT)/replication/throttle

## Description

Given the replicating system by system ID, updates the throttle definition for that system.

## Request

### Syntax

```
PUT /api/replication/throttle/?sid=4
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

None.

/?sid={sid} - return the throttle definition for the specified system.

The API accepts an array of one or more throttle objects, and an empty array if throttling is to be cleared out.

Index | Value | Type | Required
--- | --- | --- | ---
percentage | throttle percentage | long | required
days | array of days of the week this throttle applies, to | required
- | where 0 = Sunday and 6 = Saturday |
start | hour of day that throttle starts, ranging from 0 to 23 | long | required
end | hour of day that the throttle ends, ranging from 0 to 23 | long | required

The API also accepts the user's bandwidth in mbps.

Index | Value | Type | Required
--- | --- | --- | ---
bandwidth | internet bandwidth | long | required

### Response

200 success

#### Parameters



### Examples

#### Sample Request

```
PUT /api/replication/throttle/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

and data to set a 50% throttle level during the work week and 90% on the weekend with a bandwidth of 200 mpbs:

```

{
  "bandwidth": 200,
  "throttle": [
       {
            "percentage": 50,
            "days": [1 ,2, 3, 4, 5],
            "start": 8,
            "end": 18,
       },
       {
            "percentage": 90,
            "days": [0, 6],
            "start": 0,
            "end": 23,
       }
   ]
}

```

and data to remove any throttling.

```

{
  "bandwidth": 200,
  "throttle": []
}

```

### Sample Response

HTTP Status: 200 (OK)

Failed throttling changes will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)