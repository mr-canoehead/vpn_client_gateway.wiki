<img src="https://cloud.githubusercontent.com/assets/10369989/6789777/2b9926d4-d160-11e4-839f-c8ad7c389475.png" alt="warning" width="30"> <i>Warning: the VPN Client Gateway now uses the nginx web server which conflicts with the lighttpd web server installed by the Pi-hole installation script. The VPN Client Gateway cannot currently be installed on the same Raspberry Pi as Pi-hole. When a working configuration has been developed and tested, these instructions will be updated.</i>


[Pi-hole](https://pi-hole.net) is an ad blocker for your home network. <s>The VPN Client Gateway is compatible with Pi-hole, so you can run both services on the same Raspberry Pi.</s>

<h1>Adding Pi-hole to your existing VPN Client Gateway</h1>
This is very straightforward as Pi-hole has an excellent installer which checks for installed packages and prerequisites. Just run the Pi-hole [one-step automated install script](https://github.com/pi-hole/pi-hole/#one-step-automated-install) and your Pi will soon be blocking thousands of ad sites in addition to acting as your VPN Client Gateway.

Notes:

During installation the Pi-hole script will pick up the IP address of the VPN interface when setting your Pi's static IP address. Make sure you change this to the eth0 (ethernet) IPv4 address of your Pi.

The script will also ask to add firewall rules for HTTP and DNS. Make sure you select 'No' when asked.

<h1>Adding the VPN Client Gateway to your existing Pi-hole server</h1>
Since Pi-hole is already installed on your Pi, several of the required packages and prerequisites have been taken care of. Here is the additional work required to add the VPN Client Gateway:
<h2>Configure dnsmasq</h2>
This project uses the <b>dnsmasq</b> name resolution forwarding service. It has already been installed by the Pi-hole installer script, but additional configuration is required:

`sudo nano /etc/dnsmasq.conf`

Uncomment the 'domain-needed' and 'bogus-priv' settings:

```
# Never forward plain names (without a dot or domain part)
domain-needed
# Never forward addresses in the non-routed address spaces.
bogus-priv
```

Uncomment the ‘interface’ setting, set it to eth0:
```
# If you want dnsmasq to listen for DHCP and DNS requests only on
# specified interfaces (and the loopback) give the name of the
# interface (eg eth0) here.
# Repeat the line for more than one interface.
interface=eth0
```

Save the file. To pick up the changes, restart the dnsmasq service:

`sudo service dnsmasq restart`

<h2>Install openvpn</h2>
For this project, we'll use <b>openvpn</b> to provide virtual private network connections. This guide assumes the use of the Private Internet Access VPN service. If you are using the PureVPN, Newshosting VPN, or NordVPN service, please refer to the notes in [VPN Providers](https://github.com/mr-canoehead/vpn_client_gateway/wiki/VPN-Providers).

Install openvpn:

`sudo apt-get install -y openvpn`

Download the openvpn configuration files from the Private Internet Access site:

`wget https://www.privateinternetaccess.com/openvpn/openvpn.zip`

Extract the files in the pi user's home folder:

`unzip openvpn.zip -d /home/pi/openvpn`

Copy the files Certificate Revocation List and Certificate Authority certificate files to /etc/openvpn:

`sudo cp openvpn/crl.rsa.2048.pem openvpn/ca.rsa.2048.crt /etc/openvpn`

Create the file /etc/openvpn/auth.txt. This file will contain your Private Internet Access login
credentials:

`sudo nano /etc/openvpn/auth.txt`

Sample contents:
```
p8213552
svpa214S
```
The first line is your user name, the second line is your password.

Make the file read/writeable only by root:

`sudo chmod 600 /etc/openvpn/auth.txt`

Create the file /etc/openvpn/server.conf:

`sudo nano /etc/openvpn/server.conf`

The file contents should be as follows:
```
client
dev tun0
proto udp
remote us-west.privateinternetaccess.com 1198
resolv-retry infinite
keepalive 10 60
nobind
persist-key
redirect-gateway
cipher aes-128-cbc
auth sha1
tls-client
remote-cert-tls server
auth-user-pass auth.txt
comp-lzo
verb 1
reneg-sec 0
crl-verify crl.rsa.2048.pem
ca ca.rsa.2048.crt
```

Change ownership of the openvpn configuration file:

`sudo chown www-data:www-data /etc/openvpn/server.conf`

Now reboot to start the openvpn service:

`sudo reboot`

If you want to follow the connection process in the logs, open another ssh session and execute the
following command:

`sudo tail -f /var/log/syslog`

Any openvpn connection errors will be shown.

<h2>Configure iptables</h2>

The firewall used by Raspbian is configured using iptables. It allows or blocks connections based on a set of rules. In order to allow the forwarding, http, and dns connections needed for this project we'll start with a working set of iptables rules. A script to load these rules is included with the project files. If you haven't already downloaded the VPN Client Gateway project files to your Pi, do so now:

<code>wget https://github.com/mr-canoehead/vpn_client_gateway/archive/master.zip</code>

Extract the files:

<code>unzip master.zip</code>

The firewall configuration script uses the <b>iptables-persistent</b> utility to save the firewall rules so that they persist across reboots.

Install iptables-persistent:

`sudo apt-get install -y iptables-persistent`

During the installation, the program will prompt you to save the current iptables rules (ipV4 and ipV6).
Acknowledge both prompts. The iptables rules are now saved and will be re-loaded at boot time.

Run the firewall configuration script to load the iptables rules. You'll find the script in the folder vpn_client_gateway-master/fw:

`./fw-config`

<img src="https://cloud.githubusercontent.com/assets/10369989/6789777/2b9926d4-d160-11e4-839f-c8ad7c389475.png" alt="warning" width="30"> <i>Note: the firewall rules include a 'killswitch' that blocks network traffic if the VPN connection drops. If your VPN connection is not working when you load the firewall rules, your Pi won't be able to connect to the internet. Please refer to the [Kill Switch feature](https://github.com/mr-canoehead/vpn_client_gateway/wiki/Kill-Switch-feature) page for additional information.</i>

For additional information on iptables, refer to [Additional Information: Modifying iptables rules](https://github.com/mr-canoehead/vpn_client_gateway/wiki/Modifying-iptables-rules).

<h2>Enable IP forwarding and disable IPV6</h2>
`sudo nano /etc/sysctl.conf`

Uncomment the following setting:

`net.ipv4.ip_forward = 1`

Add the following line:

`net.ipv6.conf.all.disable_ipv6=1`

To enable the changes, run the following command:

`sudo sysctl -p /etc/sysctl.conf`

<h2>Install required lighttpd module</h2>
The web server <b>lighttpd</b> and several of its modules have already been installed, but we need the <b>php5-curl</b> module as well:

`sudo apt-get install -y php5-curl`

<h2>Add 'pi' user to the www-data group</h2>
Add the pi user to the www-data group:

`sudo usermod -a -G www-data pi`

Now log out and log back in to pick up the group permissions.

<img src="https://cloud.githubusercontent.com/assets/10369989/6789777/2b9926d4-d160-11e4-839f-c8ad7c389475.png" alt="warning" width="30"> <i>Note: if you don't log out and log back in to pick up the new group permissions, you'll encounter errors in subsequent operations.</i>


<h2>Add www-data user permissions</h2>
Some functions require the www-data user to be able to run commands as root. We'll grant this
permission using the sudoers file.

Edit the file /etc/sudoers.d/sudoers:

`sudo nano /etc/sudoers.d/sudoers`

Add the following lines:
```
www-data ALL=(root) NOPASSWD: /usr/sbin/service
www-data ALL=(root) NOPASSWD: /usr/sbin/update-rc.d 
www-data ALL=(root) NOPASSWD: /sbin/shutdown
www-data ALL=(root) NOPASSWD: /sbin/iptables 
www-data ALL=(root) NOPASSWD: /sbin/iptables-save 
www-data ALL=(root) NOPASSWD: /bin/su 
```

<h2>Install VPN gateway management web page files</h2>
Extract the vpn_client_gw_www.tar.gz file to /var/www/html:

<code>tar -xvf vpn_client_gw_www.tar.gz -C /var/www/html/</code>

Change ownership of the vpnmgmt directory:

<code>sudo chown www-data:www-data /var/www/html/vpnmgmt</code>

That concludes the installation process, you should now be able to access the VPN client gateway management page by accessing the url http://10.1.2.50 (replacing the IP address with the address of your Pi). You should see the following web page:

![](https://cloud.githubusercontent.com/assets/10369989/6771309/3a1ce5be-d099-11e4-9d7f-8817893a3caf.png)

<i>*Note: the list of vpn servers can be customized, please refer to [Additional Information: Modifying the list of VPN servers](https://github.com/mr-canoehead/vpn_client_gateway/wiki/Modifying-the-list-of-VPN-servers)</i>
