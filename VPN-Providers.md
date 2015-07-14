The standard setup assumes that you are using [Private Internet Access](https://www.privateinternetaccess.com/) as your VPN provider. It is possible to modify the system to support other OpenVPN providers by creating the appropriate vpnservers.xml and server.conf files.

##Newshosting##

Patrick Gr&uuml;tter has prepared configuration files that work with the [Newshosting](https://www.newshosting.com/) VPN service. These are included with the project files in the following folder:

`www/vpnmgmt/vpn_providers/newshosting`

To use these files, copy them to the appropriate folders:

```
cp vpnservers.xml /var/www/vpnmgmt/vpnservers.xml
cp server.conf /etc/openvpn/server.conf
cp server.conf /etc/openvpn/server.conf.template
```

Remember to change the ownership of server.conf and server.conf.template so that the scripts can modify the VPN server name you're connecting to:

`sudo chown www-data:www-data /etc/openvpn/server.conf /etc/openvpn/server.conf.template`

Create the file /etc/openvpn/auth.txt. This file will contain your Newshosting login
credentials:

`sudo nano /etc/openvpn/auth.txt`

Sample contents:
```
p8213552
svpa214S
```
The first line is your user name, the second line is your password.

You will need to obtain the vpn.crt certificate from Newshosting, this file should be copied to /etc/openvpn/vpn.crt

##Other VPN providers##
If you modify this project to work with other OpenVPN providers, please let me know so that we can incorporate the configuration files into the project and update the wiki.