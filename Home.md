Welcome to the hb-velux-tools wiki!

## API
The KLF 200 API is message based.
The client sends request messages to the gateway, with command code `GW_`_command_`_REQ`.
The gateway sends confirmation and notification messages to the client, with respective command codes `GW_`_command_`_CFM`, and `GW_`_notification_`_NTF`.

Normally the gateway responds to a request with the corresponding confirmation message.
However, when certain errors occur, the gateway might respond with an `ERROR` notification instead.

The gateway handles simple requests before sending the corresponding confirmation.
It continues to handle complex requests after sending the corresponding confirmation, resulting one or more notification messages.
The last notification message indicates that handling of the request has finished, in the command code, or in the message payload.

The gateway also issues unprompted notifications, typically on state changes.

### Concurrency
While the gateway, in principle, seems capable of handling multiple requests in parallel,
it seems to lock up when it receives another request before the current request has been confirmed.
In this state, the gateway no longer responds and no longer accepts new client connections, until its power has been cycled.

The gateway is documented to support two client sessions in parallel.
However, I find it often locks up, presumably because requests from the two clients aren't serialised.

Some complex requests are tagged with a client-provided session ID.
This allows the client to correlate confirmations and notifications to the request, using the session ID.

Confirmations and notifications for other complex requests can only be correlated through the respective command codes.
Effectively, this means that only one instance of these request types can be handled in parallel.

## Implementation
`VeluxClient.request()` returns a promise to the result of the request.
For simple commands, the promise resolves with the result in the confirmation.
For complex commands, the result is collected from multiple notifications.
The promise resolves with the collected result on receipt of the last notification.
Both the confirmation and the last notification are guarded with timeouts.
For now, these timeouts are fixed at 5s and 60s respectively.

`VeluxClient.request()` serialises requests, making sure no request is sent until the previous request has been confirmed.
It also delays sending a non-session complex command, while a previous instance of that same command still in being handled.

For debugging purposes, `VeluxClient` emits a `request` event for each request it's about to send,
a `notification` event for each confirmation or notification received,
and `response` event for each result.
For verbose debugging, `VelixClient` emits a `send` request before sending a message to the gateway,
and a `data` request for each message received from the gateway.

### API Requests
The table below shows an overview of the implementation status of all API requests by `VeluxClient`:

Section | Command | Parameters | Returns | Notes
-- | -- | -- | -- | --
5.1.1 | `PASSWORD_ENTER` | `password` |
5.1.2 | `PASSWORD_CHANGE` | `oldPassword`<br>`newPassword` | | untested
6.1.1 | `GET_VERSION`| | map |
6.1.3 | `GET_PROTOCOL_VERSION` | | map |
6.2 | `GET_STATE` | | map |
6.3 | `LEAVE_LEARN_STATE` | | |
6.4.1 | `SET_UTC` | | | Always sets UTC time to current time.
6.4.3 | `RTC_SET_TIME_ZONE` | | | Always sets time zone to UTC.
6.4.5 | `GET_LOCAL_TIME` | | map | Returns `time` as JavaScript `Date`.
6.5 | `REBOOT` | | | |
6.6 | `SET_FACTORY_DEFAULT` | | | not yet implemented
6.8 | `GET_NETWORK_SETUP` | | map | First byte of `address` and `gateway` is reported incorrectly as `0` (at least when configured with DHCP).
6.9 | `SET_NETWORK_SETUP` | `address`<br>`mask`<br>`gateway`<br>`dhcp` | | untested
7.2 | `CS_GET_SYSTEMTABLE_DATA` | | array |
7.5 | `CS_DISCOVER_NODES` | | | not yet implemented
7.6 | `CS_REMOVE_NODES` | | | not yet implemented
7.7 | `CS_VIRGIN_STATE` | | | not yet implemented
7.8 | `CS_CONTROLLER_COPY` | | | not yet implemented
7.9 | `CS_GENERATE_NEW_KEY` | | | not yet implemented
7.10 | `CS_RECEIVE_KEY` | | | not yet implemented
7.11 | `CS_REPAIR_KEY` | | | not yet implemented
7.12 | `CS_PGC_JOB` | | | not yet implemented
7.12 | `CS_ACTIVATE_CONFIGURATION_MODE` | | | not yet implemented
8.2.1 | `HOUSE_STATUS_MONITOR_ENABLE` | | |
8.2.3 | `HOUSE_STATUS_MONITOR_DISABLE` | | |
8.3.1 | `GET_NODE_INFORMATION` | `nodeId` | map |
8.3.4 | `SET_NODE_VARIATION` | | | not yet implemented
8.3.6 | `SET_NODE_NAME` | `nodeId`<br>`name` | |
8.3.10 | `GET_ALL_NODES_INFORMATION` | | array |
8.3.14 | `SET_NODE_ORDER_AND_PLACEMENT` | | | not yet implemented
8.4.1 | `GET_GROUP_INFORMATION` | `groupId` | map |
8.4.4 | `NEW_GROUP` | `name`<br>`velocity`<br>`nodeIds`| map | Only seems to work for user-defined groups (type 0).
8.4.6 | `SET_GROUP_INFORMATION` | `groupId`<br>`name`<br>`velocity`<br>`nodeIds`<br>`revision`| map | Revision is not updated.
8.4.8 | `DELETE_GROUP` | `groupId` | map |
8.4.11 | `GET_ALL_GROUPS_INFORMATION` | | array | Filter seems to be applied always.<br>Filter is hard coded to user-defined groups (type 0).
9.1.1 | `GET_ACTIVATION_LOG_HEADER` | | | not yet implemented
9.1.3 | `CLEAR_ACTIVATION_LOG_` | | | not yet implemented
9.1.5 | `GET_ACTIVATION_LOG_LINE` | | | not yet implemented
9.1.7 | `GET_MULTIPLE_ACTIVATION_LOG_LINES` | | | not yet implemented
10.1 | `GW_COMMAND_SEND_REQ` | `nodeIds`<br>`position` | array |
10.3 | `STATUS_REQUEST` | `nodeIds` | array
10.4 | `WINK_SEND` | `nodeIds` | array | Uses `GW_WINK_SEND_NTF` to indicate session has finished, instead of `GW_SESSION_FINISHED_NTF`.
10.5 | `SET_LIMITATION` | | | not yet implemented
10.6 | `MODE_SEND` | | | not yet implemented
10.7 | `ACTIVATE_PRODUCTGROUP` | `groupId`<br>`position`<br>`velocity` | map |
11.1 | `INITIALIZE_SCENE` | | | not yet implemented
11.2 | `INITIALIZE_SCENE_CANCEL` | | | not yet implemented
11.4 | `RECORD_SCENE` | | | not yet implemented
11.5 | `DELETE_SCENE` | | | not yet implemented
11.6 | `RENAME_SCENE` | | | not yet implemented
11.7 | `GET_SCENE_LIST` | | | not yet implemented
11.8 | `GET_SCENE_INFORMATION` | | | not yet implemented
11.10 | `ACTIVATE_SCENE` | | | not yet implemented
11.10 | `STOP_SCENE` | | | not yet implemented
12.1.1 | `SET_CONTACT_INPUT_LINK` | `inputId`<br>`sceneId`<br>`groupId`<br>`nodeId`<br>`position`<br>`velocity`<br>`successOutputId`<br>`errorOutputId` | map | Only specify one of `sceneId`, `groupId`, or `nodeId`.
12.1.3 | `REMOVE_CONTACT_INPUT_LINK` | `inputId` | map |
12.1.5 | `GET_CONTACT_INPUT_LINK_LIST` | | array |


