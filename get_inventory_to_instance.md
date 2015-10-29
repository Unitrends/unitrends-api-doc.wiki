# (GET)/inventory/to-instance

## Description

Get the mapping of a vmware or hyper-V host-specific identifier to an appliance instance ID.  For Hyper-V, the VM GUID should be passed to the API on the URL, while for VMware, the caller should pass in both the VM UUID and the Instance UUID to the API.

## Request

### Syntax

```
GET /api/inventory/to-instance/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Type | Required
---- | ---- | ----
?sid={sid} | return the instance for a particular system id | long | required
&guid={guid} | the Hyper-V VM GUID | string | required if Hyper-V
&iuuid={iuuid} | the VMware VM instanceUUID | string | required if VMware
&uuid={uuid} | the VMware UUID | string | required if VMware

## Response

200 success

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
app_name | name of application, either "VMware" or "Hyper-V" | string | always
instance_id | ID of the instance | int | always
primary_name | instance primary name | string | always
secondary_name | instance secondary name | string | always

## Examples

### Sample Request

```
GET /api/inventory/to-instance/?sid=1&guid=4A6FAFAD-2602-4320-AF55-A2D078E54CDE
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

```

{
    instance_id: 43,
    app_name: "Hyper-V 2012",
    client_name: "Win2012",
    secondary_name: "winxp"
}

```
