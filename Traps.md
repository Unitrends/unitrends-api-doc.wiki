# /traps

Manage traps.  Get trap history, optionally filtered by trap oid, add and delete trap destinations, and send a test trap.

## Resource URL

https://{applianceaddress}/api/traps

## Related Resources

/traps/{id}

/traps/{history}

## Methods

The following methods are supported for the /traps resource:

[(GET) /traps/{object id}](get_traps_history)

[(GET) /traps](get_traps_history)

[(GET) /traps/destinations](get_traps_destinations)

[(POST) /traps/destinations](post_traps_destination)

[(PUT) /traps/destinations/{destination_id}](put_traps_destination)

[(DELETE) /traps/destinations/{destination_id}](delete_traps_destination)

[(PUT) /traps/test](put_traps_test)


## Response

sample JSON response for trap history, GET /api/traps:

```
[
            "community": "public",
            "description": "Backup(s) for client win20122 marked for deletion: #8165",
            "destination": "notifications.unitrends.com",
            "object": "win20122",
            "oid": "enterprises.21865.1.2.100.0.6",
            "severity": 3,
            "status": 0,
            "system_id": 1,
            "system_name": "myUEB11",
            "time_sent": "2015-09-01 12:32:22.41134",
            "traptype": "Disk state has changed"

]
```
