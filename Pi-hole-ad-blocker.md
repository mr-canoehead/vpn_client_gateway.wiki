<h1>Introduction</h1>

[Pi-hole](http://pi-hole.net/) is a network-wide advertisement and tracking blocker which acts as a DNS 'sinkhole'. The following instructions document an installation procedure for running both Pi-hole and the VPN Client Gateway on the same Raspberry Pi. With this configuration the admin web pages for both systems are served by a single instance of the NGINX web server.

<h2>Initial setup</h2>
The initial setup instructions are the same as for a regular VPN Client Gateway installation. Follow the steps listed in:

[Part 1: Install the operating system](https://github.com/mr-canoehead/vpn_client_gateway/wiki/Installation-Guide---Part-1:-Install-the-operating-system)
 + [Prepare the SD card](https://github.com/mr-canoehead/vpn_client_gateway/wiki/Installation-Guide---Part-1:-Install-the-operating-system#prepare-the-sd-card)
 + [Perform initial setup](https://github.com/mr-canoehead/vpn_client_gateway/wiki/Installation-Guide---Part-1:-Install-the-operating-system#perform-initial-setup)
 + [Configure network](https://github.com/mr-canoehead/vpn_client_gateway/wiki/Installation-Guide---Part-1:-Install-the-operating-system#configure-network)
 + [Update Raspbian](https://github.com/mr-canoehead/vpn_client_gateway/wiki/Installation-Guide---Part-1:-Install-the-operating-system#update-raspbian)

<h2>Install Pi-hole</h2>
Now that the Pi is up and running with a basic configuration, download the Pi-hole installation script:

`wget -O basic-install.sh https://install.pi-hole.net`

Run the script, paying close attention to the installation options called out below:

`sudo bash basic-install.sh`
- Do you wish to install the web admin interface?

    Choose 'On (Recommended)'

    This will install the files for the Pi-hole admin web page

- Do you wish to install the web server (lighttpd)?

    Choose 'Off'

    This will prevent the script from installing the <b>lighttpd</b> web server which would otherwise conflict with the <b>NGINX</b> web server that we'll install later.

<h2>Fix /var/lib/misc permission issue</h2>

The Pi-hole script installs a service named <b>pihole-FTL</b> which is a slightly modified version of <b>dnsmasq</b>. This service has a configuration issue which prevents it from creating a leases file when it is configured as a <b>DHCP</b> service. This will cause problems down the road if you intend to configure your Pi as a Wifi access point.

A simple workaround for this issue is to grant the <b>pihole</b> user read-write access to `/var/lib/misc`. To do this, we'll use Access Control Lists.

Install the Access Control Lists package:

`sudo apt install -y acl`

Grant read-write permissions to the directory:

`sudo setfacl -m 'u:pihole:rwx' /var/lib/misc`

<h2>Add www.geoplugin.net to the Pi-hole whitelist</h2>

The VPN Client Gateway uses the site www.geoplugin.net to provide geolocation information via the management web page. This site is blocked by default when Pi-hole is installed. To unblock the site, add it to the Pi-hole whitelist file:

`echo 'www.geoplugin.net' | sudo tee -a /etc/pihole/whitelist.txt > /dev/null`

<img src="https://gist.github.com/mr-canoehead/09fe6f467f0d080862afd8802045e302/raw/43be712d4fef3918db22225f64500251ba387ab3/warn.png" alt="warning" width="30"> <i>Note: if you do not unblock www.geoplugin.net the VPN Client Gateway will still function, but the 'Get IP address geolocation' tool on the management web page will not work.</i>

<b>Update:</b>
<br>
<i>I have found that Pi-hole seems to 'forget' that www.geoplugin.net is whitelisted after a while, and starts blocking the site again causing the 'Get IP address geolocation' tool to fail. A temporary workaround for this is to remove www.geoplugin.net from the whitelist, then go to the Pi-hole query log and re-add it using the 'Whitelist' button.
</i>

<h2> Configure the DNS forwarder</h2>

The Pi-hole installation script installs `pihole-FTL`, a fork of the `dnsmasq` DNS forwarder. We need to configure it so that the nameservers it uses are updated when the VPN connects/disconnects:

Create a resolver config file:

`sudo nano /etc/dnsmasq-resolv.conf`

The contents should be:
```
nameserver 1.1.1.1
nameserver 1.0.0.1
```

Edit the `pihole-FTL` configuration file:

`sudo nano /etc/dnsmasq.d/01-pihole.conf`

Comment out the `no-resolv` setting, the line should be:

`#no-resolv`

Add a `resolv-file` setting that points to the resolver config file created previously:

`resolv-file=/etc/dnsmasq-resolv.conf`

Comment out all lines containing `"server="`, e.g.:
```
#server=1.1.1.1
#server=1.0.0.1
```
This forces `pihole-FTL` to use the nameservers listed in the resolver config file.

Restart the `pihole-FTL` service:

`sudo systemctl restart pihole-FTL.service`

<h2>Download the project files</h2>

Install `git`:

`sudo apt install -y git`

Clone the project repository; this will download the project files to your local system:

`git clone https://github.com/mr-canoehead/vpn_client_gateway.git`

<h2>Install the VPN Client Gateway</h2>

Now that Pi-hole is installed, you can proceed with installation of the VPN Client Gateway. Since the Pi-hole install script has already installed <b>pihole-FTL</b> (a <b>dnsmasq</b> replacement) and the <b>dnsutils</b> package, skip ahead to:

[Install openvpn](https://github.com/mr-canoehead/vpn_client_gateway/wiki/Installation-Guide---Part-2:-Install-and-configure-supporting-services#install-openvpn)

As you proceed through the installation guide, you'll see special instructions for Pi-hole installations. They'll look like this:

<details><summary><i>Click for Pi-hole instructions (ignore for normal installations)</i></summary>
<p>
<hr>
Special instructions for Pi-hole installations.
<hr>
</p>
</details>
<br>
Be sure to read these special instructions as the steps / commands may differ from a standard installation.

