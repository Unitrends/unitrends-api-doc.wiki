# (GET)/psa/tickets

## Description

Get the PSA ticket information

## Request

### Syntax

```
GET /api/psa/tickets/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The user may optionally specify sid.

### Response

200 success

### Parameters

If there is PSA ticket information, data array contains the following, otherwise it's an empty array.

Name | Description | Type | Returned
--- | --- | --- | ---
id | if successful, ticket ID, 'N/A' if error when creating the ticket | string | always
tool_name | name of the tool associated with this ticket | string | always
time_sent | timestamp indicating when the ticket was sent | string | always
severity | ticket severity, "notice", "warning" or "fatal" | string | always
description | description of the ticket request | string | always 

### Examples

#### Sample Request

```
GET /api/psa/tickets/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response
```
{
  "data": [
    {
      "id": "696601",
      "tool_name": "ConnectWise",
      "time_sent": "07/06/2016 12:15:09 pm",
      "severity": "notice",
      "description": "Summary: Test Ticket\nTicket Detail:\nThis ticket is a confirmation of correct ConnectWise configuration.\n\n"
    },
    {
      "id": "N/A",
      "tool_name": "ConnectWise",
      "time_sent": "07/05/2016 10:55:04 am",
      "severity": "notice",
      "description": "Summary: Test Ticket\nTicket Detail:\nThis ticket is a confirmation of correct                      ConnectWise configuration.\nError Detail:\nTicket  creation failed: \nServer was unable to process request. ---> The INSERT statement conflicted with the FOREIGN KEY constraint FK_SR_Service_Activity_Class. The conflict occurred in database cwwebapp_unitrends_f, table dbo.Activity_Class, column 'Activity_Class_RecID'.\r"
    },
    {
      "id": "N/A",
      "tool_name": "ConnectWise",
      "time_sent": "07/03/2016 08:22:35 pm",
      "severity": "notice",
      "description": "Summary: Test Ticket\nTicket Detail:\nThis ticket is a confirmation of correct ConnectWise configuration.\nError Detail:\nTicket  creation failed: \nServer was unable to process request. ---> The INSERT statement conflicted with the FOREIGN KEY constraint FK_SR_Service_Activity_Class. The conflict occurred in database cwwebapp_unitrends_f, table dbo.Activity_Class, column 'Activity_Class_RecID'.\r"
    },
    {
      "id": "N/A",
      "tool_name": "ConnectWise",
      "time_sent": "06/13/2016 05:44:42 pm",
      "severity": "notice",
      "description": "Summary: Test Ticket\nTicket Detail:\nThis ticket is a confirmation of correct    ConnectWise configuration.\nError Detail:\nTicket  creation failed: \nCompany ID could not be found. Please correct the company ID and try again.\n\n"
    }
  ],
  "timestamp": 1468339597
}


```