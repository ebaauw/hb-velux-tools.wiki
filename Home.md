Welcome to the hb-velux-tools wiki!

### API Commands

Section | Command | Status | Parameters | Returns | Notes
-- | -- | -- | -- | -- | --
5.1.1 | `PASSWORD_ENTER` | + | `password` |
5.1.2 | `PASSWORD_CHANGE` | ? | `oldPassword`<br>`newPassword` | | untested
6.1.1 | `GET_VERSION`| + | | map |
6.1.3 | `GET_PROTOCOL_VERSION` | + | | map |
6.2.4 | `GET_STATE` | + | | map |
6.3.1 | `LEAVE_LEARN_STATE` | + | |
6.4.1 | `SET_UTC` | + | | | Always sets UTC time to current time.
6.4.3 | `RTC_SET_TIME_ZONE` | + | | | Always sets time zone to UTC.
6.4.5 | `GET_LOCAL_TIME` | + | | map | Returns `time` as JavaScript `Date`.
6.5.1 | `REBOOT` | + | | | |
6.6.1 | `SET_FACTORY_DEFAULT` | - | | | not yet implemented
6.8.1 | `GET_NETWORK_SETUP` | + | | map | First byte of `address` and `gateway` is reported incorrectly as `0` (at least when configured with DHCP).
6.9.1 | `SET_NETWORK_SETUP` | ? | `address`<br>`mask`<br>`gateway`<br>`dhcp` | | untested

