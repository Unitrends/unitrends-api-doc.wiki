# (PUT)/archive/media/settings/{media}

## Description

**TBD** for updating configurable media settings (for tape or changers)

## Request

### Syntax

```
PUT /api/archive/media/settings/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

&sid={sid} - id of the system on which we want to return the media (tape or changer) settings.

Index | Value | Type | Required
--- | --- | --- | ---
settings | array of settings with the setting name as the array key and the setting value as the array value | array | yes

### Response

200 success

#### Parameters

TBD

### Examples

#### Sample Request

```
PUT /api/archive/media/settings/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response


```

TBD

```