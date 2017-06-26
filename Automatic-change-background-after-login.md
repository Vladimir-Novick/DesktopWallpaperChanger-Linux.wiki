###   create new file on a folder : ~/.config/autostart**

File name :
    
	~/.config/autostart/change-wallpaper-autostart.desktop


	[Desktop Entry]
		Type=Application
		Exec=/var/lib/vlad/change_background.py
		Hidden=true
		NoDisplay=true
		X-GNOME-Autostart-enabled=true
		Name[en_US]=change background
		Name=change background
		Comment[en_US]=
		Comment=change background after login

###  Create file: /var/lib/vlad/change_background.py


	import locale
	import os
	import re

	try:  # try python 3 import
	    from urllib.request import urlopen
	    from urllib.request import urlretrieve
	    from configparser import ConfigParser
	except ImportError:  # fall back to python2
	    from urllib import urlretrieve
	    from urllib2 import urlopen
	    from ConfigParser import ConfigParser

	import xml.etree.ElementTree as ET

	import gi

	gi.require_version('Gtk', '3.0')
	gi.require_version('Notify', '0.7')
	from gi.repository import Gio
	from gi.repository import Gtk
	from gi.repository import Notify

	import random
	import sys


	def getFile(path):

	  files = os.listdir(path);
	  index = random.randrange(0, len(files));
	  return files[index];

	def change_background(filename):
	    set_gsetting('org.gnome.desktop.background', 'picture-uri',
		         filename)
	    
	def set_gsetting(schema, key, value):
	    gsettings = Gio.Settings.new(schema)
	    gsettings.set_string(key, value)
	    gsettings.apply()    

	# replace with the actual path to the active  folder
	path = "/home/vlad/Wallpapers"

	fileName = getFile(path);

	fullpash = "file://" + path + "/" + fileName;

	change_background(fullpash);





###  set file as executable 
	sudo chmod a+x /var/lib/vlad/change_background.py


