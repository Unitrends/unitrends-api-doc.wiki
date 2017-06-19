# (GET)/replication/assets

## Description

Gets the list of replicating assets for the system specified by system ID.  If the asset is included in a replication job, both the job name and the target name are also returned.  If an *orphan* instance, i.e., an instance that is configure to replicate but for which no replication job exists, no job name or target is included.

## Request

### Syntax

```
GET /api/replication/assets/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

&sid - get assets for the specified system

## Response

200 success

### Parameters

### Response

200 success

#### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
app_id| application ID for this instance | int | always
app_name | application name | string | always
client_name | client name | string | always
id | instance id | int | always
primary_name | instance primary name | string | always
secondary_name | instance secondary name | string | if applicable
job_name | name of joborder containing this instance | string | always, unless an orphan instance
target | name of backup copy target appliance | string | always, unless an orphan instance

## Examples

### Sample Request

```
GET /api/replication/assets/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response
```
{
    "replicating": [
        {
            "app_id": 51,
            "app_name": "Hyper-V 2012",
            "client_id": "",
            "client_name": "Win-hv",
            "id": 59,
            "job_name": "Backup Copy Job",
            "primary_name": "Host Component (AzMan Security Database for Hyper-V)",
            "target": "My-HVFree"
        },
        {
            "app_id": 51,
            "app_name": "Hyper-V 2012",
            "client_id": "",
            "client_name": "Win-hv",
            "id": 57,
            "job_name": "Backup Copy Job",
            "primary_name": "Win-Exchg-2013-AD-242",
            "target": "My-HVFree"
        },
        {
            "app_id": 40,
            "app_name": "VMware",
            "app_type": "VMware",
            "client_id": 2,
            "client_name": "vCenter-RRC",
            "id": 94,
            "primary_name": "localhost.localdomain",
            "secondary_name": "zen"
        }
    ],
    "timestamp": 1464897632
}
```