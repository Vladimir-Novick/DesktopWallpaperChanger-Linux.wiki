### You need the dbus-monitor and user autostart configuration.

* 1 - You must create new file on a folder: ~/.config/autostart

   Create a file  : ~/.config/autostart/unlock_monitor.desktop , with these contents:

		
		[Desktop Entry]
		  Type=Application
		  Exec=/usr/local/bin/unlock_monitor
		  Hidden=false
		  NoDisplay=false
		  X-GNOME-Autostart-enabled=true
		  Name[en_US]=unlock_monitor
		  Name=unlock_monitor
		  Comment[en_US]=unlock_monitor
		  Comment=unlock_monitor
		


* 2 - Create new bash file /usr/local/bin/unlock_monitor , with these contents:

  
		#!/bin/bash
		dbus-monitor --session "type=signal,interface=com.canonical.Unity.Session" --pr$
		| while read dbusmsg; do
  		  if [[ "$dbusmsg" =~ Unlocked$ || "$dbusmsg" =~ NameAcquired$ ]] ; then
     		   sleep 5
     		    /var/lib/vlad/change_background.py
     		   # ...
  		  fi
		done

The dbus-monitor is used to start a session bus instance of dbus-daemon from a shell script. It would normally be called from a user's login scripts.

* 3  - set files as executable:

				
		sudo chmode a+x /usr/local/bin/unlock_monitor
		sudo chmode a+x /var/lib/vlad/change_background.py

 4 - Reboot your machine to pick up the configuration changes. Simply reloading the DBus server configuration is not sufficient. 
		