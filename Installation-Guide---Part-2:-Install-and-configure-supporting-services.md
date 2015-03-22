Now that the base OS is installed, we will install and configure the supporting services needed for this project. These services include a DNS forwarder, openvpn, and logrotate.

<h2>Install the DNS forwarder</h2>

The DNS forwarder will accept DNS requests from clients and forward them to real name servers (e.g. Google's 8.8.8.8). This will prevent DNS leaks when clients are using the Pi as a router/gateway:

<code>sudo apt-get install dnsmasq</code>

Edit /etc/dnsmasq.conf. Uncomment the domain-needed and bogus-priv settings:

<code>sudo nano /etc/dnsmasq.conf</code>

Uncomment the domain-needed and bogus-priv settings:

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
<h2>Install openvpn</h2>
For this project, we'll use openvpn to provide virtual private network connections. This guide assumes the use of the Private Internet Access VPN service.

Install openvpn:

<code>sudo apt-get install openvpn</code>

Download the openvpn configuration files from the Private Internet Access site:

<code>wget --no-check-certificate https://www.privateinternetaccess.com/openvpn/openvpn.zip</code>

Extract the files in the pi user's home folder:

<code>unzip openvpn.zip -d /home/pi/openvpn</code>

Copy the files Certificate Revocation List and Certificate Authority certificate files to /etc/openvpn:

<code>sudo cp openvpn/crl.pem openvpn/ca.crt /etc/openvpn</code>

Create the file /etc/openvpn/auth.txt. This file will contain your Private Internet Access login
credentials:

<code>sudo nano /etc/openvpn/auth.txt</code>

Sample contents:
```
p8213552
svpa214S
```
The first line is your user name, the second line is your password.

Create the file /etc/openvpn/server.conf:

<code>sudo nano /etc/openvpn/server.conf</code>

The file contents should be as follows:
```
client
dev tun0
proto udp
remote us-west.privateinternetaccess.com 1194
resolv-retry infinite
nobind
persist-key
persist-tun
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

Copy this file to a template (the template will be used by the VPN switcher script):

<code>sudo cp /etc/openvpn/server.conf /etc/openvpn/server.conf.template</code>

Change ownership of the openvpn configuration files:

<code>sudo chown www-data:www-data /etc/openvpn/server.conf /etc/openvpn/server.conf.template</code>

Now restart the openvpn service:

<code>sudo service openvpn restart</code>

If you want to follow the connection process in the logs, open another ssh session and execute the
following command:

<code>sudo tail -f /var/log/syslog</code>

Any openvpn connection errors will be shown.

<h2>Configure logrotate</h2>
To prevent log files from eating up disk space, we'll use logrotate. This service comes pre-installed in the Raspbian build. Edit the logrotate configuration file:

<code>sudo nano /etc/logrotate.conf</code>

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
The firewall used by Raspbian is configured using iptables. It allows or blocks connections based on a set of rules. In order to allow the forwarding, http, and dns connections needed for this project we'll start with a working set of iptables rules. A script to load these rules is included with the files distributed with this document. Make the script executable:

<code>sudo chmod +x ./vpn_client_gw_script.fw</code>

Run the script to load the rules:

<code>sudo ./vpn_client_gw_script.fw</code>

To save these rules so that they reload at boot time, we'll use the iptables-persistent utility.

Install iptables-persistent:

<code>sudo apt-get install iptables-persistent</code>

During the installation, the program will prompt you to save the current iptables rules (ipV4 and ipV6).
Acknowledge both prompts. The iptables rules are now saved and will be re-loaded at boot time.

For additional information iptables, refer to [Additional Information: Modifying iptables rules](https://github.com/mr-canoehead/vpn_client_gateway/wiki/Modifying-iptables-rules).

<h2>Enable IP forwarding</h2>
<code>sudo nano /etc/sysctl.conf</code>

Uncomment the following setting:
```
net.ipv4.ip_forward = 1
```
<hr>
[Proceed to Part 3: Install web server, php, and web page files](https://github.com/mr-canoehead/vpn_client_gateway/wiki/Installation-Guide---Part-3:-Install-web-server,-php,-and-web-page-files)