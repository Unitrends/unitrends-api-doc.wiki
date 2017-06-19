# /virtual_clients

Manage virtual clients for Windows Instant Recovery.

## Resource URL

https://{applianceaddress}/api/virtual_clients

## Related Resources

## Methods

The following methods are supported for the /virtual_clients resource.  The first set of APIs is used when configuring a virtual client.

[(GET)/virtual_clients](get_virtual_clients)

[(GET)/virtual_clients/supported](get_virtual_clients_supported)

[(GET)/virtual_clients/candidates](get_virtual_client_candidates)

[(GET)/virtual_clients/targets](get_virtual_clients_targets)

[(GET)/virtual_clients/snapshot_info](get_wir_vm_snapshot_info)

[(GET)/virtual_clients/{id}/details](get_virtual_clients_id_details)

[(GET)/virtual_clients/{id}/backup_history](get_virtual_clients_id_backup_history)

[(GET)/virtual_clients/{id}/state](get_virtual_clients_id_state)

[(POST)/virtual_clients](post_virtual_client)

[(PUT)/virtual_clients/{id}](put_virtual_client)

[(DELETE)/virtual_clients/{id}](delete_virtual_client)

The following APIs manage the operation of a virtual client.

[(PUT)/virtual_clients/audit/start/{id}](put_virtual_client_audit)

[(PUT)/virtual_clients/audit/stop/{id}](put_virtual_client_audit)

[(PUT)/virtual_clients/live/start/{id}](put_virtual_client_live)

[(PUT)/virtual_clients/live/stop/{id}](put_virtual_client_live)

[(PUT)/virtual_clients/restores/stop/{id}](put_virtual_client_restores)

[(PUT)/virtual_clients/restores/start/{id}](put_virtual_client_restores)


