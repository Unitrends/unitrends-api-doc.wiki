# (GET)/replication/sources

## Description

Gets the list of replication sources for the target/local system.  If no sources are configured, an empty array is returned.

The returned list will include both fully configured as well as pending sources.  Fully configured and functional sources are in the systems table and each source has a system id, while pending sources are not yet in the table, and await target _acceptance_ before they will be added to the target's systems table.

If a source is only managed and is not replicating, it will not be returned in this API.  To get a list of all systems in the systems table, users should call the more general [(GET)/systems](get_systems) API.

## Request

### Syntax

```
GET /api/replication/sources
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

None.

This API is run on a replication target and returns the systems actively replicating or requesting replication.

### Response

200 success

#### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
id | system id | int | if not pending target acceptance
name | system name | string | always
host | system ip address or hostname | string | always
role | system role | string | always
- | Replication Source - source system that is managed and replicating |
- | Non-Managed Replication Source - source system that is replicating but not managed |
- | Pending Source - source system that has requested replication but not yet confirmed  by the target |
version | version of software on the source system | string | always
-  | unknown by default |
mb_size | total capacity of the source in MB | long | always
mb_free | free capacity of the source in MB | long |always
asset_tag | asset tag of the source appliance | string | if role is "Pending Source"
status | source status: one of | string | always
- | pending, accepted, rejected, failed, complete |
customer (1) | customer name associated with source | string | always, may be "Default Customer"
customer_id (1) | customer ID | long | always
location (1) | location name associated with the source | string | always, may be "Default Location"
location_id (1) | location ID | long | always

Note:  Items marked by (1) are not in Release 1.0, nor are the _customers_ resource and APIs to manage them.

### Examples

#### Sample Request

```
GET /api/replication/sources
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response
```
{
    "sources": [
        {
            "id": 2,
            "name": "UEB-2.eb35b9f7-31ed-4201-a221-9d1819caadf2",
            "host": "174.21.194.121",
            "version": "8.0.1-2014122201",
            "role": "Replication Source",
            "customer": "Acme",
            "customer_id": 2,
            "location": "San Diego, CA",
            "location_id": 3,
            "mb_size": 4000000,
            "mb_free": 2000000
        },
        {
            "id": 4,
            "name": "Recovery-200.200-01-014",
            "host": "174.21.194.18",
            "version": "7.5.0-2014082101",
            "role": "Non-Managed Replication Source",
            "customer": "Google",
            "customer_id": 3,
            "location": "San Jose, CA",
            "location_id": 4,
            "mb_size": 2000000,
            "mb_free": 1500000
        },
        {
            "name": "Recovery-833.Pixar.800-03-134",
            "host": "174.21.192.28",
            "version": "7.4.0-6-2014032101",
            "customer": "Acme",
            "customer_id": 2,
            "location": "San Diego, CA",
            "location_id": 3,
            "role": "Pending Source",
            "asset_tag": "833-003-114",
            "mb_size": 2000000,
            "mb_free": 1500000
        }
    ]
}


```