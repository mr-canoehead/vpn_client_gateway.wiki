Now that the base OS is installed, we will install and configure the supporting services needed for this project. These services include a DNS forwarder, openvpn, and logrotate.

<h2>Install the DNS forwarder</h2>

The DNS forwarder will accept DNS requests from clients and forward them to real name servers (e.g. Google's 8.8.8.8). This will prevent DNS leaks when clients are using the Pi as a router/gateway. We'll use <b>dnsmasq</b> as our DNS forwarder for this project:

`sudo apt-get install dnsmasq`

Edit /etc/dnsmasq.conf:

`sudo nano /etc/dnsmasq.conf`

Uncomment the 'domain-needed' and 'bogus-priv' settings:

```
# Never forward plain names (without a dot or domain part)
domain-needed
# Never forward addresses in the non-routed address spaces.
bogus-priv
```

Uncomment the 'no-resolv' setting:
```
# If you don't want dnsmasq to read /etc/resolv.conf or any other
# file, getting its servers from this file instead (see below), then
# uncomment this.
no-resolv
```

Add Google's DNS servers 8.8.8.8 and 8.8.4.4:
```
# Add other name servers here, with domain specs if they are for
# non-public domains.
#server=/localnet/192.168.0.1
server=8.8.8.8
server=8.8.4.4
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
For this project, we'll use <b>openvpn</b> to provide virtual private network connections. This guide assumes the use of the Private Internet Access VPN service. If you are using the Newshosting VPN service, please refer to the notes in [VPN Providers](https://github.com/mr-canoehead/vpn_client_gateway/wiki/VPN-Providers).

Install openvpn:

`sudo apt-get install openvpn`

Download the openvpn configuration files from the Private Internet Access site:

`wget --no-check-certificate https://www.privateinternetaccess.com/openvpn/openvpn.zip`

Extract the files in the pi user's home folder:

`unzip openvpn.zip -d /home/pi/openvpn`

Copy the files Certificate Revocation List and Certificate Authority certificate files to /etc/openvpn:

`sudo cp openvpn/crl.pem openvpn/ca.crt /etc/openvpn`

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
remote us-west.privateinternetaccess.com 1194
resolv-retry infinite
keepalive 10 60
nobind
persist-key
redirect-gateway
ca ca.crt
tls-client
remote-cert-tls server
auth-user-pass auth.txt
comp-lzo
verb 1
reneg-sec 0
crl-verify crl.pem
```

Change ownership of the openvpn configuration file:

`sudo chown www-data:www-data /etc/openvpn/server.conf`

Now restart the openvpn service:

`sudo service openvpn restart`

If you want to follow the connection process in the logs, open another ssh session and execute the
following command:

`sudo tail -f /var/log/syslog`

Any openvpn connection errors will be shown.

<h2>Configure logrotate</h2>
To prevent log files from eating up disk space, we'll use <b>logrotate</b>. This service comes pre-installed in the Raspbian build. Edit the logrotate configuration file:

`sudo nano /etc/logrotate.conf`

I would suggest changing the rotate frequency to daily, and the backlogs to 4. Here is what the top
section of the file should look like:
```
# see "man logrotate" for details
# rotate log files daily
daily
# keep 4 days worth of backlogs
rotate 4
```
<h2>Configure iptables</h2>
The firewall used by Raspbian is configured using iptables. It allows or blocks connections based on a set of rules. In order to allow the forwarding, http, and dns connections needed for this project we'll start with a working set of iptables rules. A script to load these rules is included with the project files. If you haven't already downloaded the VPN Client Gateway project files to your Pi, do so now:

<code>wget https://github.com/mr-canoehead/vpn_client_gateway/archive/master.zip</code>

Extract the files:

<code>unzip master.zip</code>

Run the firewall script to load the iptables rules. You'll find the script in the folder vpn_client_gateway-master/fw:

`sudo ./vpn_client_gw_script.fw`

To save these rules so that they reload at boot time, we'll use the <b>iptables-persistent</b> utility.

Install iptables-persistent:

`sudo apt-get install iptables-persistent`

During the installation, the program will prompt you to save the current iptables rules (ipV4 and ipV6).
Acknowledge both prompts. The iptables rules are now saved and will be re-loaded at boot time.

For additional information on iptables, refer to [Additional Information: Modifying iptables rules](https://github.com/mr-canoehead/vpn_client_gateway/wiki/Modifying-iptables-rules).

<h2>Enable IP forwarding</h2>
`sudo nano /etc/sysctl.conf`

Uncomment the following setting:
```
net.ipv4.ip_forward = 1
```
To enable the change, run the following command:

`sudo sysctl -p /etc/sysctl.conf`
<hr>
[Proceed to Part 3: Install web server, php, and web page files](https://github.com/mr-canoehead/vpn_client_gateway/wiki/Installation-Guide---Part-3:-Install-web-server,-php,-and-web-page-files)