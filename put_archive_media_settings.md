# (PUT)/archive/media/settings/{device}

## Description

Updates configurable media settings (for tape or changers)

## Request

### Syntax

```
PUT /api/archive/media/settings/{device}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

device - name of device to update settings for, string

&sid={sid} - id of the system on which we want to return the media (tape or changer) settings.

Index | Value | Type | Required
--- | --- | --- | ---
settings | array of settings with the setting name as the array key and the setting value as the array value | array | yes

### Response

200 success


### Examples


#### Sample Request
```
PUT /api/archive/media/settings/IBM ULTRIUM-HH6 tape/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```
```
{
   "settings": {
     "is_available" : "true"
   }

}
```

#### Sample Response


```

{
    "result": [
        {
            "code": "0"
        }
    ]
}

```