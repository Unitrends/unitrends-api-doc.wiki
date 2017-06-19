# /credentials

Manage credentials.  Associate credentials with instances and/or applications.

## Resource URL

https://{applianceaddress}/api/credentials

## Related Resources

## Methods

The following methods are supported for the /credentials resource.

[(GET)/credentials/default](get_credentials_default)

[(GET)/credentials/named](get_credentials_named)

[(GET)/credentials/application](get_credentials_application)

[(GET)/credentials](get_credentials)  

[(GET)/credentials/full/{id}](get_credentials_full)

[(GET)/credentials/vmware](get_credentials_vmware)

[(POST)/credentials](post_credentials)

[(PUT)/credentials/{id}](put_credentials)

[(DELETE)/credentials/{id}](delete_credentials)


To associate or disassociate credentials with a particular instance, application, or professional services automation tool, use the following:

[(PUT)/credentials/bind/instance/{id}](put_credentials_bind_instance)

[(DELETE)/credentials/bind/instance](delete_credentials_bind_instance)

[(PUT)/credentials/bind/client/{id}](put_credentials_bind_client)

[(DELETE)/credentials/bind/client](delete_credentials_bind_client)

[(PUT)/credentials/bind/psa/{id}](put_credentials_bind_psa)

[(DELETE)/credentials/bind/psa/{id}](delete_credentials_bind_psa)

[(PUT)/credentials/bind/forum/{id}](put_credentials_bind_forum)

[(DELETE)/credentials/bind/forum/{id}](delete_credentials_bind_forum)

[(DELETE)/credentials/bind/target](delete_credentials_bind_target)
