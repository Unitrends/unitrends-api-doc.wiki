# (PUT)/license/?sid={sid}

## Description

Updates the license on the specified system.

## Request

### Syntax

```
PUT api/license/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
feature_string | formatting string of licensed features | string | required
key | license key | string | required
expiration_date | expiration date in 'MM/DD/YYYY' or 'none' if no expiration | string | optional

## Response

### Parameters

## Examples

### Sample Request

```
PUT api/license/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

data passed in:

```
{
   "key": "65336cef793dfbe982d39d5ae2a90cf6f59cf164",
   "feature_string": "ENTRR,MUX=10,VM=50,SOC=100,SRV=50,WRK=50,VC=INF,RC=INF,D2D=INF,ENC,ADX,APP=30"
}
```

### Sample Response

HTTP Status: 200 (OK)

Failed license update will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
