# (GET)/date-time/timezones

## Description

Returns the list of valid timezones.

## Request

### Syntax

```
GET /api/date-time/timezones/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

### Response

200 success

#### Parameters

Returns an array of valid timezone strings.

### Examples

#### Sample Request

```
GET /api/date-time/timezones/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response


```
{
    "timezone": [
        "Africa/Abidjan",

        ...
          [complete list here]
        ...

        "Pacific/Wake",
        "Pacific/Wallis"
    ]
}



```
