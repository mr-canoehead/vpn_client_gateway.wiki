The standard setup assumes that you are using [Private Internet Access](https://www.privateinternetaccess.com/) as your VPN provider. It is possible to modify the system to support other OpenVPN providers by creating the appropriate vpnservers.xml and vpncgw.conf files.

The following OpenVPN service providers have been tested with the VPN Client Gateway, and their respective configuration files are included with the project:

<h2>Mullvad</h2>

Configuration files for the [Mullvad VPN](https://www.mullvad.net/) service are included with the project, they can be found in the following folder:

`application/vpn_providers/mullvad`

To use these files, copy them to the appropriate folders:

```
cp vpnservers.xml /opt/vpncgw/vpnservers.xml
cp vpncgw.conf /etc/openvpn/client/vpncgw.conf
```

Remember to change the ownership of vpncgw.conf so that the scripts can modify the VPN server name you're connecting to:

`sudo chown www-data:www-data /etc/openvpn/client/vpncgw.conf`

Update `/etc/dhcpcd.conf` with Mullvad's public non-logging DNS server. The `domain_name_servers` line should look like this:

`static domain_name_servers=193.138.219.228`

Create the file `/etc/openvpn/client/auth.txt`. This file will contain your Mullvad login credentials:

`sudo nano /etc/openvpn/client/auth.txt`

Sample contents:
```
1929892142949189
abcdefg
```
The first line is your Mullvad account number, the second line is your password.

You will need to obtain the `mullvad_ca.crt` certificate and `mullvad_crl.pem` certificate revocation list from Mullvad, these files should be copied to `/etc/openvpn/client`. These files are included with the Linux configuration files provided by Mullvad:

go to https://mullvad.net/en/download/config/, enter your Mullvad account number, and choose the following options:
- Platform: Linux
- Region: All
- Port: Default (UDP)

click 'Download', extract the downloaded file and copy `mullvad_ca.crt` and `mullvad_crl.pem` to `/etc/openvpn/client` on the VPN Client Gateway.

Restart the openvpn service:

`sudo service openvpn-client@vpncgw restart`

openvpn should connect to Mullvad's VPN server using the credentials you configured in `/etc/openvpn/client/auth.txt`

If you have issues connecting, try running openvpn manually by doing the following:

1) change directory to /etc/openvpn/client:

`cd /etc/openvpn/client`

2) stop the openvpn service

`sudo service openvpn-client@vpncgw stop`

3) run openvpn:

`sudo openvpn --config vpncgw.conf`

openvpn will output a log of its connection sequence, any errors should be displayed.

<h2>PureVPN</h2>

Configuration files for the [PureVPN](https://www.purevpn.com) service are included with the project, they can be found in the following folder:

`application/vpn_providers/purevpn`

To use these files, copy them to the appropriate folders:

```
cp vpnservers.xml /opt/vpncgw/vpnservers.xml
cp vpncgw.conf /etc/openvpn/client/vpncgw.conf
```

Remember to change the ownership of vpncgw.conf so that the scripts can modify the VPN server name you're connecting to:

`sudo chown www-data:www-data /etc/openvpn/client/vpncgw.conf`

Create the file /etc/openvpn/client/auth.txt. This file will contain your PureVPN login
credentials:

`sudo nano /etc/openvpn/client/auth.txt`

Sample contents:
```
p8213552
svpa214S
```
The first line is your user name, the second line is your password.

You will need to obtain the ca.crt certificate and Wdc.key keyfile from PureVPN, these files should be copied to /etc/openvpn/client. These files are included with the Linux configuration files provided by PureVPN:

`wget https://s3-us-west-1.amazonaws.com/heartbleed/linux/linux-files.zip`

<h2>Newshosting</h2>

Patrick Gr&uuml;tter has prepared configuration files that work with the [Newshosting](https://www.newshosting.com/) VPN service. These are included with the project files in the following folder:

`application/vpn_providers/newshosting`

To use these files, copy them to the appropriate folders:

```
cp vpnservers.xml /opt/vpncgw/vpnservers.xml
cp vpncgw.conf /etc/openvpn/client/vpncgw.conf
```

Remember to change the ownership of vpncgw.conf so that the scripts can modify the VPN server name you're connecting to:

`sudo chown www-data:www-data /etc/openvpn/client/vpncgw.conf`

Create the file /etc/openvpn/client/auth.txt. This file will contain your Newshosting login
credentials:

`sudo nano /etc/openvpn/client/auth.txt`

Sample contents:
```
p8213552
svpa214S
```
The first line is your user name, the second line is your password.

You will need to obtain the vpn.crt certificate from Newshosting, this file should be copied to /etc/openvpn/client/vpn.crt

<h2>NordVPN</h2>

Robert McLellan originally prepared configuration files that work with the [NordVPN](https://www.nordvpn.com/) VPN service. These were included with the project files in the following folder:

`application/vpn_providers/nordvpn`

A script is now provided `nordvpn.sh` in the same folder that when run as root (i.e sudo) will:
* download the certificates and configuration files for all nordvpn servers.
* create the `vpnservers.xml` file.
* create the directories `/opt/vpncgw` and `/etc/openvpn/client/nordvpn` if they don't exist.
* copy the newly created `vpnservers.xml` and the `vpncgw.conf` file to `/opt/vpncgw/vpnservers.xml` and `/etc/openvpn/client/vpncgw.conf` respectively.
* copy the nordvpn certificate files to `/etc/openvpn/client/nordvpn`.

The script is a bash script that will generate and run python code.  The python code uses version 2 syntax which, as of now (2019.10), is still the default for Raspbian.  Dependencies for this are the python modules: `lxml` and `pycountry`.  You will / have installed `lxml` as part of the vpncgw installation procedures: [_install the application server_](https://github.com/mr-canoehead/vpn_client_gateway/wiki/Installation-Guide-Part-3:-Install-web-server,-application-server,-and-web-page-files#install-the-application-server) 

The basic servers chosen in the script should be a personnel choice, the examples in the script should provide enough for you to edit as you see fit. 

Remember to change the ownership of vpncgw.conf so that the scripts can modify the VPN server name you're connecting to:

`sudo chown www-data:www-data /etc/openvpn/client/vpncgw.conf`

Create the file /etc/openvpn/client/auth.txt. This file will contain your NordVPN login
credentials:

`sudo nano /etc/openvpn/client/auth.txt`

Sample contents:
```
youremail@provider.com
svpa214S
```
The first line is your user name, the second line is your password.

I'd recommend adding the NordVPN DNS servers to your /etc/dnsmasq.conf file in order to ensure you're DNS queries appear local

```
server=103.86.96.100
server=103.86.99.100
```

The DNS server ip's and the address's for the configuration files and certificates in the `nordvpn.sh` script should not be considered static - they have changed in recent years.  Please check they are current (i.e. google)

<h2>Other VPN providers</h2>
If you modify this project to work with other OpenVPN providers, please let me know so that we can incorporate the configuration files into the project and update the wiki.