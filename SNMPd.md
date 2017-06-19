# /snmpd

Manage the SNMP daemon configuration.

## Resource URL

https://{applianceaddress}/api/snmpd

## Related Resources

[/traps](Traps) - manage SNMP trap destinations, view trap history, send a test trap

## Methods

The following methods are supported for the /snmpd resource:

[(GET) /snmpd](get_snmpd)

[(PUT) /snmpd](put_snmpd)


## Response

Sample JSON response for SNMP daemon configuration, GET /api/snmpd:

```
{
    "data": {
        "community": "notpublic",
        "enabled": 1
    },
    "timestamp": 1457527923
}

```
