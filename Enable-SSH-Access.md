WPS button hotplug event

Alcatel or EE have also wrote a hotplug button event trigger to enable the dropbear service. It is present at /etc/hotplug.d/button/buttons. This is achieved by holding the WPS button for 15 or more seconds and then releasing it. The hotplug event code that is present checks for the WPS button press event and the duration it has been held down for. If all the conditions are met, the dropbear config is modified and the daemon started without rebooting.

This hotplug event was found on the HH70_E1_02.00_24 firmware. It may not be present in older firmware versions. I have only been able to verify it is not present in HH70_E1_02.00_18 but this was the only EE firmware sample I could find that is [publicly available](https://firmware.gem-flash.com/index.php?a=downloads&b=file&id=68053).

```bash
#!/bin/sh
logger the button was $BUTTON and the action was $ACTION the time is $SEEN

if [ "$BUTTON" = "wps" -a "$ACTION" = "released" -a "$SEEN" -ge 15 ];then
  logger enable dropbear the time is $SEEN
  uci set dropbear.@dropbear[0].enable='1'
  /etc/init.d/dropbear start
fi
```

The timing is key as the duration must be a minimum of 15 seconds to trigger this event. Using a timer app or any clock that counts seconds in real time will help you hold the WPS button for the right length of time. You can however hold it for longer than 15 seconds and this will also enable SSH as the condition is greater than or equal to 15 seconds -ge.

The uci set command doesn't actually change the config because uci commit dropbear is missing and would be required to modify dropbear config itself, however as the service itself is started this is less of a problem and you can the go ahead and enable it permanently once you've done the button press sequence. As the router is using OpenWrt, the filesystem is writable in most areas so changes can be persisted.

What’s that password again? Oh yeah **root:oelinux123**. Also the admin account is **admin:admin**, even though the web interface password is different.