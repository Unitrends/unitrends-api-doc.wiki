# (PUT)/encryption/{action}/?sid={sid}

## Description

Updates encryption as specified by the action.

## Request

### Syntax

```
POST /api/encryption/{action}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Available actions are:

* enable - enable encryption and turn on
* disable - disable encryption and turn off
* persistent - make encryption be persistent across a reboot so it does not require user intervention
* not-persistent - configure encryption so that if a reboot occurs the user will need to re-enter the passphrase to restart the encryption engine.
* passphrase - change the passphrase.


For the _enable_, _disable_, _persistent_, and _not-persistent_ actions, the user must pass in the following parameter:

Parameter | Description | Type | Required
--- | --- | --- | ---
passphrase | current system passphrase | string | required


For the _passphrase_ action, the user must pass in the following parameters:

Parameter | Description | Type | Required
--- | --- | --- | ---
current_passphrase | current system passphrase | string | required
new_passphrase | new system passphrase | string | required

## Response

### Parameters

200 (HTTP OK) on success.

## Examples

### Sample Request

```
PUT /api/encryption/enable/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
     "passphrase":  "my_current_passphrase"
}

```

### Sample Response

HTTP Status: 200 (OK)

Failed encryption changes will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
