# (GET)/storage/targets/{target}/?sid=2

## Description

Gets the lun information based on the inputs.  If the user specifies host and port, returns the list of iSCSI LUNs for the given target, otherwise the FC LUNs are returned.

## Request

### Syntax

```
GET /api/storage/targets/{target}/?sid={sid}
GET /api/storage/targets/{target}/?sid={sid}&host={host}&port={port}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
/{id}| return only the storage targets specified by id | GET /api/storage/targets/target2/?sid=1
&nbsp; | &nbsp; | GET /api/storage/targets/target2/?sid=1&host=mySAN&port=24

### Response

200 success with array of available LUNS (integers) of iSCSI (if host and port are specified) or FC targets on the system.

#### Parameters

### Examples

#### Sample Request 1

```
GET /api/storage/targets/target2/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response 1

```

{
    "type": "FC",
    "lunx": [
            3,
            17,
    ]
}

```

#### Sample Request 2

```
GET /api/storage/targets/target2/?sid=1&host=mysan&port=24
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response 2

```

{
    "type": "iSCSI",
    "luns": [
            3,
            4,
    ]
}

```
