# (GET)/certification/networks

## Description

Get the certification (RDR) networks for the specified system.

## Request

### Syntax

```
GET /api/certification/networks/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```


### Parameters

Index | Value | Type | Required
--- | --- | --- | ---
network_type | 'recovery' or 'test' | string | required 
id | return only the network specified by the id | int | optional

## Response

200 success

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
id | network id | TBD (int?  string ?) | always
name | network name | string | always

## Examples

### Sample Request

```
GET /api/certification/networks/?network_type=recovery&sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```



```
