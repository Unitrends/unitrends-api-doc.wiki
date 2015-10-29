# (GET)/storage/targets

## Description

Gets the target information based on the information passed in.  If the user specifies host and port, returns the list of iSCSI targets, otherwise the FC targets are returned.

## Request

### Syntax

```
GET /api/storage/targets/?sid={sid}
GET /api/storage/targets/?sid={sid}&host={host}&port={port}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
/{id}| return only the storage targets specified by id | GET /api/storage/targets/?sid=1
- | -  | GET /api/storage/targets/?sid=1&host=mySAN&port=24

### Response

200 success with array of names of iSCSI (if host and port are specified) or FC targets on the system.

#### Parameters

### Examples

#### Sample Request 1

```
GET /api/storage/targets/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response 1

```

{
    "type": "FC",
    "targets": [
            "target1",
            "target2"
    ]
}

```

#### Sample Request 2

```
GET /api/storage/targets/?sid=1&host=mysan&port=24
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response 2

```

{
    "type": "iSCSI",
    "targets": [
            "target1",
            "target2"
    ]
}

```
