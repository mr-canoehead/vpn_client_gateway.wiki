The standard setup assumes that you are using [Private Internet Access](https://www.privateinternetaccess.com/) as your VPN provider. It is possible to modify the system to support other OpenVPN providers by creating the appropriate vpnservers.xml and server.conf files.

##PureVPN##
Configuration files for the [PureVPN](https://www.purevpn.com) service are included with the project, they can be found in the following folder:

`www/vpnmgmt/vpn_providers/purevpn`

To use these files, copy them to the appropriate folders:

```
cp vpnservers.xml /var/www/html/vpnmgmt/vpnservers.xml
cp server.conf /etc/openvpn/server.conf
```

Remember to change the ownership of server.conf so that the scripts can modify the VPN server name you're connecting to:

`sudo chown www-data:www-data /etc/openvpn/server.conf`

Create the file /etc/openvpn/auth.txt. This file will contain your PureVPN login
credentials:

`sudo nano /etc/openvpn/auth.txt`

Sample contents:
```
p8213552
svpa214S
```
The first line is your user name, the second line is your password.

You will need to obtain the ca.crt certificate and Wdc.key keyfile from PureVPN, these files should be copied to /etc/openvpn/. These files are included with the Linux configuration files provided by PureVPN:

`wget https://s3-us-west-1.amazonaws.com/heartbleed/linux/linux-files.zip`

##Newshosting##

Patrick Gr&uuml;tter has prepared configuration files that work with the [Newshosting](https://www.newshosting.com/) VPN service. These are included with the project files in the following folder:

`www/vpnmgmt/vpn_providers/newshosting`

To use these files, copy them to the appropriate folders:

```
cp vpnservers.xml /var/www/vpnmgmt/vpnservers.xml
cp server.conf /etc/openvpn/server.conf
```

Remember to change the ownership of server.conf so that the scripts can modify the VPN server name you're connecting to:

`sudo chown www-data:www-data /etc/openvpn/server.conf`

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

##NordVPN##

Robert McLellan has prepared configuration files that work with the [NordVPN](https://www.nordvpn.com/) VPN service. These are included with the project files in the following folder:

`www/vpnmgmt/vpn_providers/nordvpn`

To use these files, copy them to the appropriate folders:

```
cp vpnservers.xml /var/www/vpnmgmt/vpnservers.xml
cp server.conf /etc/openvpn/server.conf
```

Remember to change the ownership of server.conf so that the scripts can modify the VPN server name you're connecting to:

`sudo chown www-data:www-data /etc/openvpn/server.conf`

Create the file /etc/openvpn/auth.txt. This file will contain your NordVPN login
credentials:

`sudo nano /etc/openvpn/auth.txt`

Sample contents:
```
youremail@provider.com
svpa214S
```
The first line is your user name, the second line is your password.

I'd recommend adding the NordVPN DNS servers to your /etc/dnsmasq.conf file in order to ensure you're DNS queries appear local

```
server=162.242.211.137
server=78.46.223.24
```

You will need to obtain the various certificates from NordVPN, these files should be copied to /etc/openvpn/; they should be accessible [here](https://nordvpn.com/api/static/ca_and_tls_auth_certificates.zip).

I've added a new bash script (in my fork, not yet merged) to update the NordVPN servers as they appear to be changing constantly.  In order to update the servers run /var/www/vpnmgmt/vpn_providers/nordvpn/vpn_update.sh as sudo.

##Other VPN providers##
If you modify this project to work with other OpenVPN providers, please let me know so that we can incorporate the configuration files into the project and update the wiki.