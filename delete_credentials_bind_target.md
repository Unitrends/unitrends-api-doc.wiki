# (DELETE)/credentials/bind/target

## Description

Delete the association of credentials to the specified target.  Note that this also deletes the target credentials and the binding between the two.

## Request

### Syntax

```
DELETE /api/credentials/bind/target/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

A single target name.

### Response

Status code, Status string

#### Parameters


### Examples

#### Sample Request

```
DELETE /api/credentials/bind/target
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
{
    "target": [
        {
            "target_name": "Backup Copy Appliance"
        }
    ]
}

```

#### Sample Response

```
200 Success
```
