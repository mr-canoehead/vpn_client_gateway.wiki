If you are installing the VPN Client Gateway on OSMC, you need to be aware of a few things that differ from the standard install documented in the wiki:
<h2>Network connection</h2>
By default OSMC uses DHCP to establish a network connection. To assign it a static address, use the Raspbmc Settings app in Kodi:

Uncheck <b>Use DHCP</b>

Enter the network connection info, here are example values:
- IP address: 10.1.2.3
- Subnet mask: 255.255.255.0
- Gateway: 10.1.2.1 (set to the address of your main router)
- DNS server: 8.8.8.8 (Google's DNS)

Check **Update Now**

Click **OK**

Reboot the Pi, then go in to <b>System&#x279e;System Info&#x279e;Network</b> to verify the network configuration.

##Web server##
This project uses the **lighttpd** web server. Since Kodi has a built-in web server which binds to port 80, we need to configure lighttpd to bind to a different port. We'll use port 8080 since the firewall rules allow TCP connections from the LAN on that port.

Edit the lighttpd configuration file:

`sudo nano /etc/lighttpd/lighttpd.conf`

Change the server port:

`server.port = 8080`

Save the file, then restart the web server to pick up the change:

`sudo service lighttpd restart`

To access the VPN Client Gateway management web page use the url:

http://10.1.2.3:8080/

of course replacing the IP address with the address of your Pi.

##Firewall##
I ran into issues trying to use **iptables-persistent** on OSMC, the program exits with an error. To load the firewall rules at boot time, I run the firewall script by using **rc.local**

Create a directory for the firewall script:

`sudo mkdir /etc/fw`

Copy the firewall script:

`sudo cp vpn_client_gw_script.fw /etc/fw`

Edit rc.local:

`sudo nano /etc/rc.local`

Add the following lines:

```
/etc/fw/vpn_client_gw_script.fw
exit 0
```

The firewall rules will be loaded on the next reboot.

<h2>Transmission</h2>
Transmission is an open source BitTorrent client. By installing the Transmission 'server' on the Pi, you can let the Pi manage your downloads. Transmission provides a web interface which allows you to monitor, add, and remove torrents. Transmission's web server binds to port 9091, the firewall rules allow TCP connections to this port from the LAN by default.

Install the Transmission 'server':

`sudo apt-get install transmission-daemon`


Edit the configuration file:

`sudo nano /etc/transmission-daemon/settings.json`

Transmission uses a whitelist to control which devices can connect to it. You can add individual IP addresses or address ranges to the list. I disabled whitelisting:

`"rpc-whitelist-enabled": false,`

Remember to set the download directory location. In my case, it points to an NFS share on my desktop:

`    "download-dir": "/media/media/downloads",`

To pick up the changes, send the daemon a reload command:

`invoke-rc.d transmission-daemon reload`

*Note: the daemon overwrites the config file on exit, so you can't just restart the transmission-daemon service to pick up the changes.