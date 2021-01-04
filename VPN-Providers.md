The standard setup assumes that you are using [Private Internet Access](https://www.privateinternetaccess.com/) as your VPN provider. It is possible to modify the system to support other OpenVPN providers by creating the appropriate vpnservers.xml and vpncgw.conf files.

The following OpenVPN service providers have been tested with the VPN Client Gateway, and their respective configuration files are included with the project:

## ExpressVPN

Configuration files for the [ExpressVPN](https://expressvpn.com/) service are included with the project, they can be found in the following folder:

`application/vpn_providers/expressvpn`

To use these files, copy them to the appropriate folders:

```
sudo cp vpnservers.xml /opt/vpncgw/vpnservers.xml
sudo cp vpncgw.conf /etc/openvpn/client/vpncgw.conf
```

Remember to change the ownership of `vpncgw.conf` so that the scripts can modify the VPN server name you're connecting to:

`sudo chown www-data:www-data /etc/openvpn/client/vpncgw.conf`

#### Install ExpressVPN certificates and keys

A number of certificates and keys are required for connecting to ExpressVPN servers. To download these, log in to your ExpressVPN account and then go to the [Manual setup](https://www.expressvpn.com/setup#manual) page. On that page, look for the following:

>4. <b>Optional</b>: If your OpenVPN client requires you to enter certificates and keys separately, you can get them from this <ins>ZIP file</ins>.

Click on the ZIP file link to download it, then copy it to the RPi and extract the archive contents to the folder `/etc/openvpn/client`:

`sudo unzip my_expressvpn_keys.zip -d /etc/openvpn/client/`

Now find your OpenVPN login credentials on the [Manual setup](https://www.expressvpn.com/setup#manual) page, look for 'Username:' and 'Password:'

*Note: These credentials are not your ExpressVPN website login credentials, they are a username/password pair specifically meant for connecting via OpenVPN.*

Create an `auth.txt` file containing your ExpressVPN OpenVPN credentials:

`sudo nano /etc/openvpn/client/auth.txt`

example contents:
```
dvw9bi4678gxuny9dhm9
1rxe07sie0dqj0erg48i
```

The first line is your ExpressVPN OpenVPN username, the second line is your ExpressVPN OpenVPN password. Ensure that there are no trailing spaces on either line.

Make the file read/writeable only by root:

`sudo chmod 600 /etc/openvpn/client/auth.txt`


#### Configure the DNS switcher script

When the VPN is connected we want to use ExpressVPN's nameservers to resolve DNS queries. To accomplish this you must modify `/etc/openvpn/client/change_dns.sh` and add ExpressVPN's nameservers.

Go to the [MediaStreamer](https://www.expressvpn.com/setup#mediastreamer) setup page and look for the server IP addresses, they are labeled `MediaStreamer IP #1` and `MediaStreamer IP #2`

Copy the DNS switcher script to `/etc/openvpn/client`:

`sudo cp vpn_client_gateway/application/scripts/change_dns.sh /etc/openvpn/client/`

Now modify the script, adding a line containing the ExpressVPN MediaStreamer IP addresses:

`sudo nano /etc/openvpn/client/change_dns.sh`

Comment out any active lines that contain `SERVERS_VPN_CONNECTED=`

Add a line containing the two MediaStreamer IP addresses, e.g.:

`SERVERS_VPN_CONNECTED=(1.2.3.4 1.2.3.5)`

*Note: the IP addresses shown are not real addresses, they are for illustrative purposes only. You must use the MediaStreamer IP addresses shown on the ExpressVPN MediaStreamer setup page.*

Now that the ExpressVPN files are installed and configured restart the RPi:

`sudo reboot`

After rebooting, view the management web page; it should show ExpressVPN servers. The Advanced view shows all available VPN servers.

<h2>Surfshark</h2>

Configuration files for the [Surfshark](https://www.surfshark.com) VPN service are included with the project, they can be found in the following folder:

`application/vpn_providers/surfshark`

To use these files, copy them to the appropriate folders:

```
sudo cp vpnservers.xml /opt/vpncgw/vpnservers.xml
sudo cp vpncgw.conf /etc/openvpn/client/vpncgw.conf
```

Remember to change the ownership of vpncgw.conf so that the scripts can modify the VPN server name you're connecting to:

`sudo chown www-data:www-data /etc/openvpn/client/vpncgw.conf`

To obtain your Surfshark OpenVPN credentials, go to the following web page:

https://my.surfshark.com/vpn/manual-setup/main

Click on the "Credentials tab" (center of the page), this will show your OpenVPN username and password.

Create the file /etc/openvpn/client/auth.txt. This file will contain your Surfshark OpenVPN login
credentials:

`sudo nano /etc/openvpn/client/auth.txt`

Sample contents:
```
acev491395939GA53WF59aK7
i515cx9jahdLf29GhnVXSiOw
```
The first line is your user name, the second line is your password. Ensure that there are no trailing spaces as these will cause authentication to fail.

#### Surfshark certificate and key

To download your Surfshark CA certificate and TLS key, click on the "Files" tab (center of the page). Scroll all the way down to the bottom of the list, under "Other configuration files" click on "CA&TLS certificates". This will download a zip file containing your Surfshark CA certificate and TLS key.

Copy the zip file to your Raspberry Pi and extract it:

`unzip Surfshark_CA\&TLS.zip`

then copy the certificate and key files to `/etc/openvpn/client':

`sudo cp {surfshark_ca.crt,surfshark_tls.key} /etc/openvpn/client`

#### Configure the DNS switcher script

Edit the DNS switcher script:

`sudo nano /etc/openvpn/client/change_dns.sh`

Comment out the active `SERVERS_VPN_CONNECTED=` line and uncomment the Surfshark line for this setting:

`SERVERS_VPN_CONNECTED=(162.252.172.57 149.154.159.92)`

Now your VPN Client Gateway will use Surfshark's DNS servers for name resolution when the VPN is connected.

#### Reboot

To apply your changes, reboot the RPi. Your VPN tunnel should now be connected to a Surfshark server, and the Basic/Advanced views will show Surfshark server locations.

## PrivadoVPN

Project contributor @Hobbabobba created the configuration files for use with [PrivadoVPN](https://privado.io), they can be found in the following folder:

`application/vpn_providers/privado`

To use these configuration files, copy them to the appropriate directories on your system:

```
sudo cp vpnservers.xml /opt/vpncgw/vpnservers.xml
sudo cp vpncgw.conf /etc/openvpn/client/vpncgw.conf
sudo cp change_dns.sh /etc/openvpn/client/change_dns.sh
```
Make the DNS switcher script executable:

`sudo chmod u+x /etc/openvpn/client/change_dns.sh`

Obtain your PrivadoVPN OpenVPN credentials via their support page. Note that these credentials are different from the username/password you use to log in to their website.

Create the file `/etc/openvpn/client/auth.txt`, this file will contain your PrivadoVPN OpenVPN login
credentials:

`sudo nano /etc/openvpn/client/auth.txt`

Sample contents:
```
acev491395939GA53WF59aK7
i515cx9jahdLf29GhnVXSiOw
```
The first line is your user name, the second line is your password. Ensure that there are no trailing spaces as these will cause authentication to fail.

Download and extract the PrivadoVPN configuration files:

```
wget https://privado.io/apps/ovpn_configs.zip
unzip ovpn_configs.zip -d ~/openvpn
```
Extract the PrivadoVPN CA certificate from one of the `.ovpn` files, e.g.:

```
~/vpn_client_gateway/application/scripts/extract_ifile.sh --tag=ca --input=~/openvpn/ams-005.ovpn --output=~/openvpn/ca.crt
sudo cp ~/openvpn/ca.crt /etc/openvpn/client/ca.crt
```
#### Reboot

To apply your changes, reboot the RPi. Your VPN tunnel should now be connected to a PrivadoVPN server, and the Basic/Advanced views will show PrivadoVPN server locations.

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