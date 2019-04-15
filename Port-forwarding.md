Port forwarding allows computers on the internet to connect to a service on your home network. For example, you may wish to host a web page using a server on your home network and make it available to computers outside your home network. Port forwarding can be used to accomplish this. VPN providers take various approaches to supporting port forwarding, so implementing it with your configuration may differ from the example discussed in the following sections. Some VPN providers don't support port forwarding at all. Since my VPN provider is Private Internet Access (PIA) I'll discuss configuring the VPN Client Gateway to support port forwarding using their service. I have successfully implemented port forwarding for two different scenarios:

1) forwarding http requests to a fixed port on an internal server running an http server, thus making a simple web page accessible via the internet
2) forwarding traffic to the listening port of <b>transmission-daemon</b> running on an intenal server, thus allowing it to seed torrents to peers.
	
I have included scripts for setting up these two scenarios in the project files, you can find them in the `fw/port_forwarding` folder. The `port_forwarding.sh` script contains a number of settings that you must modify to match your implementation.

Before configuring port forwarding, you must re-run the `fw-config` script and <b>allow local network access from the VPN Client Gateway</b>. If you don't allow local network access, port forwarding traffic will be blocked.

<img src="https://gist.github.com/mr-canoehead/09fe6f467f0d080862afd8802045e302/raw/43be712d4fef3918db22225f64500251ba387ab3/warn.png" alt="warning" width="30"> <i>Note: Before setting up port forwarding you must be aware of the security risk involved. Opening a port to a computer on your home network may give potential attackers access to that computer, and indeed to all computers on your network. The safest approach when using port forwarding is to implement it in a DMZ network that is isolated from your main network. If a computer in the DMZ is compromised, computers on your main network will remain secure.</i>

## Port forwarding with Private Internet Access
PIA supports port forwarding on a subset of their servers. Currently those servers are:

- CA Toronto
- CA Montreal
- Netherlands
- Switzerland
- Sweden
- France
- Germany
- Romania
- Israel

PIA provides a simple Application Programming Interface (API) for turning on port forwarding for your VPN session.

When the API is called, PIA will enable port forwarding for your current VPN session and the API will return a JSON file containing the external port number assigned to your VPN session. The external port number may change over time, and will definitely change if your VPN session disconnects and reconnects. You will need to call the port forwarding API on a regular basis to maintain port forwarding. I suggest setting up a cron job to call the `enable_port_forwarding.sh` script on an hourly basis.

A modified version of the PIA port forwarding script is included with the project files in the `fw/port_forwarding` directory. The modified version does the following:

- calls the PIA port forwarding API, and if a port assignment is made:
- updates the port forwarding firewall rules
- restarts the DDNS service to update the DDNS account with the current external IP address (optional)
- sends an email with the new port number (optional)
- updates transmission-daemon on a remote server (optional)

The port forwarding script includes a number of settings that you will need to modify to make it functional for your implementation.

You can download the stock PIA port forwarding script via the following link:

https://privateinternetaccess.com/installer/port_forwarding.sh

## Dynamic DNS
<i>If you are using port forwarding for <b>transmission-daemon</b>, skip this section.</i>

Since the 'public' IP address of our VPN connection will change over time, we need a way to keep track of it. The easiest way to do this is by using a Dynamic DNS (DDNS) service. A DDNS service provides you with a hostname (e.g. 'myhost.dynu.net') that resolves to your VPN's current public IP address. I am using [Dynu DNS](https://www.dynu.com) as my DDNS service.

The Dynu DDNS service is kept in sync using <b>ddclient</b>. After signing up for a Dynu DNS account, install the DDNS client:

`sudo apt install -y ddclient`

Configure ddclient with your Dynu DNS account credentials, and the hostname you chose for your service:

`sudo nano /etc/ddclient.conf`

```bash
# ddclient configuration for Dynu
#
# /etc/ddclient.conf
daemon=60                                                    # Check every 60 seconds.
syslog=yes                                                   # Log update msgs to syslog.
mail=root                                                    # Mail all msgs to root.
mail-failure=root                                            # Mail failed update msgs to root.
pid=/var/run/ddclient.pid                                    # Record PID in file.

use=web, web=checkip.dynu.com/, web-skip='IP Address'        # Get ip from server.
server=api.dynu.com                                          # IP update server.
protocol=dyndns2
login=<myloginlogin>                                         # Your username.
password=<mypassword>                                        # Password or MD5/SHA256 of password.
myhost.dynu.net                                              # List one or more hostnames one on each line.
```

Now restart the ddclient service:

`sudo service ddclient restart`

Your hostname should now resolve to the external IP address of your current VPN session.

## JSON query tool
The port forwarding script uses <b>jq</b> to process the JSON file returned by the PIA API. Install the `jq` package:

`sudo apt install -y jq`

## Port forwarding firewall rules
The VPN Client Gateway will continue to block all incoming connections until you configure the firewall rules to support port forwarding.

The example iptables rules shown below will allow incoming connections on the external port to be forwarded to an internal web server via the VPN Client Gateway. Here are the assumptions for these example firewall rules:

External port assigned by PIA: 43691

Internal web server IP address: 10.1.2.10

Internal web server listening port: 8080

```bash
# prerouting rule:
iptables -A PREROUTING -t nat -i tun+ -p tcp --dport 43691 -j DNAT --to 10.1.2.10:8080 -m comment --comment "port forwarding http"

# create port forwarding rule chain:
iptables -N port_forwarding_vpn
iptables -t filter -A port_forwarding_vpn -i tun+ -p tcp -d 10.1.2.10 --dport 8080 -j ACCEPT

# add port forwarding rule chain to the vpn forwarding rule chain
iptables -A forward_rules_vpn -j port_forwarding_vpn
```
You will need to modify these rules to match your implementation.

Assuming that the firewall rules are in place and a web server is listening on the internal server, we should be able to access it from a computer outside the network via the url:
http://myhost.dynu.net:43691

## Updating the firewall rules

Since the port assigned by PIA will change over time we need a way to update the port forwarding firewall rules to match. Scripts to do this is are included with the project files. We can configure the openvpn service to run these scripts by using the `up` and `down` directives in `/etc/openvpn/server.conf`

Here is an example:
```bash
up "/usr/local/bin/enable_port_forwarding.sh &"
up-restart
down "/usr/local/bin/disable_port_forwarding.sh"
```
The `up` directive tells openvpn to  run the `enable_port_forwarding.sh` script when openvpn establishes a connection to PIA's server.
The `up-restart` directive tells openvpn to run the `enable_port_forwarding.sh` script whenever openvpn re-connects on an existing VPN session.
The `down` directive will run the `disable_port_forwarding.sh` script when the openvpn service is stopped, e.g. by disabling VPN via the management web page.

Note: if you are using port forwarding, ensure that you <i>do not include the <b>persist-tun</b> directive in the openvpn configuration file</i>. Including this directive will prevent openvpn from running the port forwarding script in the event that the VPN connection drops and re-connects.

## Email notifications
<i>If you are using port forwarding for <b>transmission-daemon</b>, skip this section.</i>

It is helpful to receive an email notification with the current port number assigned by PIA whenever the assigned port changes. The port forwarding script included with the project files uses the <b>ssmtp</b> program to send an email whenever the port forwarding script runs and a new port is assigned by PIA. I use Google's GMail SMTP service to deliver the notifications.

Install ssmtp:

`sudo apt install -y ssmtp`

Update the configuation file with your GMail credentials:

`sudo nano /etc/ssmtp/ssmtp.conf`

```bash
#
# Config file for sSMTP sendmail
#
# The person who gets all mail for userids < 1000
# Make this empty to disable rewriting.
#root=postmaster

# The place where the mail goes. The actual machine name is required no 
# MX records are consulted. Commonly mailhosts are named mail.domain.com
#mailhub=mail

# Where will the mail seem to come from?
#rewriteDomain=

# The full hostname
#hostname=raspberrypi

# Are users allowed to set their own From: address?
# YES - Allow the user to specify their own From: address
# NO - Use the system generated From: address
#FromLineOverride=YES

root=<yourgmailaddress>@gmail.com
mailhub=smtp.gmail.com:465
FromLineOverride=YES
AuthUser=<yourgmailaddress>@gmail.com
AuthPass=<yourgmailpassword>
UseTLS=YES
```
Change the permissions on the configuration file so that it can only be read by root; this prevents other users from viewing your GMail credentials:

`sudo chmod 600 /etc/ssmtp/ssmtp.conf`

Note that when you first attempt to send a notification via smtp, Google will alert you via email asking if you want 'less secure applications' to be able to send mail using your account. You'll need to acknowledge this before notifications can be sent from your VPN Client Gateway.

You need to modify the port forwarding script with the relevant email addresses and Gmail authentication user/password.

### Port forwarding for transmission-daemon
Port forwarding allows an instance of <b>transmission-daemon</b> running on your home network to seed torrents to peers. Normally this is done by configuring the bittorrent client to set up port forwarding automatically (by interacting with your router via upnp). However, when using a VPN Client Gateway we must do the opposite; we must tell transmission-daemon to listen on a specified port for peer communication. This is accomplished by using the <b>transmission-remote</b> program. When the port forwarding script requests a port forwarding assignment from PIA and a new port assignment is received, the script runs transmission-remote to update transmission-daemon with the new port number. It also commands transmission-daemon to resume any active torrents.

Install the transmission-cli package:

`sudo apt install -y transmission-cli`

There is an example `enable_port_forwarding.sh` script included in the project files for enabling port forwarding for transmission-daemon. Notice that it uses the `--updatetransmission` and `--copyport` options.

You must configure `/etc/openvpn/server.conf` with the `up` and `down` directives so that the appropriate scripts are called when openvpn establishes a new connection, or disconnects from an existing one.







