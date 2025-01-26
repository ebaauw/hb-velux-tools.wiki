Welcome to the hb-velux-tools wiki!

## API
The KLF 200 API is message based.
The client sends request messages to the gateway, with command code `GW_`_command_`_REQ`.
The gateway sends confirmation and notification messages to the client, with respective command codes `GW_`_command_`_CFM`, and `GW_`_notification_`_NTF`.

Normally the gateway responds to a request with the corresponding confirmation message.
However, when certain errors occur, the gateway might respond with an `ERROR` notification instead.

Handling of a simple requests finishes before the corresponding confirmation.
Complex requests continue to be handled after the corresponding confirmation, resulting one or more notification messages.
The last notification message indicates that processing has finished.

The gateway also issues unprompted notifications, typically on state changes.

### Concurrency
Although the gateway is documented to support two client sessions in parallel, I find it often locks up.




`async VeluxClient.request()` returns a promise to the result of the request.
For simple commands, the promise resolves with the result in the confirmation.
For complex commands, the result is collected from multiple notifications.
The promise resolves with the collected result on receipt of the last notification.
Both the confirmation and the last notification are guarded with timeouts.
For now these timeouts are fixed at 5s and 60s respectively.

For debugging purposes, `VeluxClient` emits a `request` event for each request it's about to send,
a `notification` event for each confirmation or notification received
and `response` event for each result.
For verbose debugging, `VelixClient` emits a 

Optionally the gateway responds with one or more notification messages, with command code `GW_`_notification_`_NTF`
Each message contains a command code
Requests are issued by sending a request command, `GW_`_command_`_REQ`.
The gateway responds with a confirmation message

### API Requests
An API request are named .
Each API request has a corresponding confirmation command, `GW_`_command_`_CFM`, or an error notification, `GW_ERROR_NTF`.
Simple requests end with the confirmation; complex requests 

The table below shows an overview of the implementation status of all API requests.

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
8.4.4 | `NEW_GROUP` | | | not yet implemented
8.4.6 | `SET_GROUP_INFORMATION` | | | not yet implemented
8.4.8 | `DELETE_GROUP` | | | not yet implemented
8.4.11 | `GET_ALL_GROUPS_INFORMATION` | | array |
9.1.1 | `GET_ACTIVATION_LOG_HEADER` | | | not yet implemented
9.1.3 | `CLEAR_ACTIVATION_LOG_` | | | not yet implemented
9.1.5 | `GET_ACTIVATION_LOG_LINE` | | | not yet implemented
9.1.7 | `GET_MULTIPLE_ACTIVATION_LOG_LINES` | | | not yet implemented
10.1 | `GW_COMMAND_SEND_REQ` | `nodeIds`<br>`position` | array |
10.3 | `STATUS_REQUEST` | `nodeIds` | array
10.4 | `WINK_SEND` | `nodeIds` | array | Uses `GW_WINK_SEND_NTF` to indicate session has finished, instead of `GW_SESSION_FINISHED_NTF`.
10.5 | `SET_LIMITATION` | | | not yet implemented
10.6 | `MODE_SEND` | | | not yet implemented
10.7 | `ACTIVATE_PRODUCTGROUP` | `groupId` | | not yet implemented
11.1 | `INITIALIZE_SCENE` | | | not yet implemented
11.2 | `INITIALIZE_SCENE_CANCEL` | | | not yet implemented
11.4 | `RECORD_SCENE` | | | not yet implemented
11.5 | `DELETE_SCENE` | | | not yet implemented
11.6 | `RENAME_SCENE` | | | not yet implemented
11.7 | `GET_SCENE_LIST` | | | not yet implemented
11.8 | `GET_SCENE_INFORMATION` | | | not yet implemented
11.10 | `ACTIVATE_SCENE` | | | not yet implemented
11.10 | `STOP_SCENE` | | | not yet implemented
12.1.1 | `SET_CONTACT_INPUT_LINK` | | | not yet implemented
12.1.3 | `REMOVE_CONTACT_INPUT_LINK` | | | not yet implemented
12.1.5 | `GET_CONTACT_INPUT_LINK_LIST` | | | not yet implemented


