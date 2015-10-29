# (GET)/archive/media/configurable

## Description

**TBD** for returning tape configuration information.

## Request

### Syntax

```
GET /api/archive/media/configurable/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

&sid={sid} - id of the system on which we want to return the configurable media (tape or changer).

### Response

200 success

#### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
name | media name | string | always
vendor | device vendor | string | always
model | device model | string | always
serial | device serial number | string | always
type | type of device ('tape' or 'changer') | string | always
is_available | whether or not the media is set up for archive use | boolean | always

### Examples

#### Sample Request

```
GET /api/archive/media/configurable/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response


```

TBD

```