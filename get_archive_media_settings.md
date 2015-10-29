# (GET)/archive/media/settings/{device}

## Description

**TBD** for returning configurable media settings (for tape or changers)

## Request

### Syntax

```
GET /api/archive/media/settings/{device}?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

&sid={sid} - id of the system on which we want to return the media (tape or changer) settings.

### Response

200 success

#### Parameters

TBD

### Examples

#### Sample Request

```
GET /api/archive/media/settings/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response


```

TBD

```