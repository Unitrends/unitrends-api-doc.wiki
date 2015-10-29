# (GET)/retention

## Description

Gets the GFS retention settings for the specified instances. If nothing is specified, GFS retention settings for all instances are retrieved.

## Request

### Syntax

```
GET /api/retention/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

One or more of the optional filters can be included. They are:

Filter | Description | Example
---- | ---- | ----
client_id | return only the settings of the instances related to the specified client | GET /api/retention/?client_id={id}
app_id | return only the settings of the instances of the type of the application specified by app_id | GET /api/retention/?app_id={id}
uuid | return only the settings of the instances related to the ESX server specified | GET /api/retention/?uuid={id}
instance_id | return only the settings of the specified instance | GET /api/retention/?instance_id={id}
sid | return the settings of the instances on the specified system, if not mentioned specifies the local system details | GET /api/retention/?sid={id}

### Response

200 success

#### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
client_id | client ID | long | always
app_id | application ID | long | always
app_name | name of application | string | always
instance_id | instance ID | long | always
instance_name | instance name; returns node name if instance name is empty | string | always
policy_id | policy ID | long | always
policy_name | name of policy | string | always, may be empty string(not associated with any policy)
days | number of days the backups are to be retained  | long | always, may be 'Forever'
weeks | number of weekly backups to retain | long | always, may be 'Forever'
months | number of monthly backups to retain | long | always, may be 'Forever'
years | number of yearly backups to retain | long | always, may be 'Forever'


### Example

#### Sample Request

```
GET /api/retention
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response

```
{
    "data": [
        {
            "client_id": 1,
            "app_id": 1,
            "app_name": "file-level",
            "instance_id": 1,
            "instance_name": "file-level",
            "policy_id": 0,
            "policy_name": "",
            "days": 0,
            "weeks": 0,
            "months": 0,
            "years": 0
        },
        {
            "client_id": 2,
            "app_id": 40,
            "app_name": "VMware",
            "instance_id": 3,
            "instance_name": "localhost.immed-sbs.local|Exchange 2010",
            "policy_id": 1,
            "policy_name": "30-days",
            "days": 30,
            "weeks": "Forever",
            "months": 0,
            "years": 0
        },
        
    ]
}



```