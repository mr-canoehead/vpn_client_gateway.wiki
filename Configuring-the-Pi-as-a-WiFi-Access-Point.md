These instructions assume that you've already set up your Raspberry Pi as a VPN Client Gateway using the ethernet LAN interface.

After completing this setup your Pi will act as a WiFi access point and will forward traffic from wireless clients through the VPN tunnel. If you disable VPN via the management web page, traffic from wireless clients will be forwarded via your normal internet connection.

Adding WiFi access point functionality to your VPN Client Gateway is accomplished using the <b>dnsmasq</b> and <b>hostapd</b> services.

First we need to prevent the <b>dhcpcd</b> service from managing the wireless network interface. This is done by adding the following line to /etc/dhcpcd.conf:

`denyinterfaces wlan0`

This line must be added before the first 'interface' line. Edit the configuration file:

`sudo nano /etc/dhcpcd.conf`

After adding the denyinterfaces line, your dhcpcd.conf should look similar to this:

```
denyinterfaces wlan0
interface enxb827eb123456
static ip_address=10.1.2.50/24	
static routers=10.1.2.1
static domain_name_servers=209.222.18.222 209.222.18.218
```

<h2>Configure the wireless network interface</h2>

We need to assign a static IP address to the wlan0 interface. This can be done via an interface file in /etc/network/interfaces.d/

Create a new interface file:

`sudo nano /etc/network/interfaces.d/wlan0`

Add the static IP address, network, etc. as shown in the following example, modifying them to suit your network. Note that the network and IP addresses must be different from your existing network.

```
allow-hotplug wlan0
iface wlan0 inet static
	address 10.2.2.1
	netmask 255.255.255.0
	network 10.2.2.0
	broadcast 10.2.2.255
```
Now restart dhcpcd:

`sudo service dhcpcd restart`

and reload the wireless network configuration:

`sudo ifdown wlan0; sudo ifup wlan0`

<h2>Install and configure hostapd</h2>

The <b>hostapd</b> service manages the wireless access point and handles authentication.

Install hostapd:

`sudo apt install -y hostapd`

Create a new hostapd configuration file:

`sudo nano /etc/hostapd/hostapd.conf`

An example configuration file is show below. Be sure to change the passphrase. You can also modify the SSID and channel number if needed:

```
# This is the name of the WiFi interface we configured above
interface=wlan0

# Use the nl80211 driver with the brcmfmac driver
driver=nl80211

# This is the name of the network
ssid=Pi3-AP

# Use the 2.4GHz band
hw_mode=g

# Use channel 6
channel=6

# Enable 802.11n
ieee80211n=1

# Enable WMM
wmm_enabled=1

# Enable 40MHz channels with 20ns guard interval
ht_capab=[HT40][SHORT-GI-20][DSSS_CCK-40]

# Accept all MAC addresses
macaddr_acl=0

# Use WPA authentication
auth_algs=1

# Require clients to know the network name
ignore_broadcast_ssid=0

# Use WPA2
wpa=2

# Use a pre-shared key
wpa_key_mgmt=WPA-PSK

# The network passphrase
wpa_passphrase=raspberry

# Use AES, instead of TKIP
rsn_pairwise=CCMP
```
We need to tell hostapd where to find the configuration file:

`sudo nano /etc/default/hostapd`

Find the line `#DAEMON_CONF=""` and replace it with `DAEMON_CONF="/etc/hostapd/hostapd.conf"`


<h2>Configure dnsmasq</h2>

<details><summary><i>Click for Pi-hole instructions (ignore for normal installations)</i></summary>
<p>
<hr>
Create a pihole-FTL configuration file:

`sudo nano /etc/dnsmasq.d/wifi_ap.conf`

The contents should be:

```
interface=wlan0
no-dhcp-interface=eth0
dhcp-range=10.2.2.50,10.2.2.100,12h
```

<hr>
</p>
</details>
<br>

The <b>dnsmasq</b> service will manage address assignment for the wireless access point. Edit the configuration file:

`sudo nano /etc/dnsmasq.conf`

Add an interface line for wlan0:

`interface=wlan0`

We don't want dnsmasq to give out IP addresses on the ethernet LAN, so turn off dhcp on the ethernet interface by adding the following line:

`no-dhcp-interface=eth0`

* Note that your ethernet interface may not be named 'eth0' if "Predictable Network Interface Names" is enabled on your Pi.

Give dnsmasq a range of IP addresses to assign on the wireless network by adding the following line. Note that the address range must be on the same subnet as you configured in /etc/network/interfaces.d/wlan0:

`dhcp-range=10.2.2.50,10.2.2.100,12h`

That's it, now reboot your Pi:

`sudo reboot`

<img src="https://cloud.githubusercontent.com/assets/10369989/6789777/2b9926d4-d160-11e4-839f-c8ad7c389475.png" alt="warning" width="30"> <i>Note: you will not be able to connect to the new wireless network until you configure the firewall to allow wireless network traffic</i>

<h2>Configure the firewall</b>

Check the VPN Client Gateway management web page to verify that VPN is enabled.

Run the firewall configuration script which is included with the project files:

`./vpn_client_gateway-master/fw/fw-config`

Choose "Configure the firewall rules"

When prompted to choose your Primary LAN interface, select the ethernet interface 'eth0'.

The script will then ask if you want the VPN Client Gateway to forward traffic for other LAN interfaces. Choose "Yes".

When prompted to choose an additional LAN interface, select 'wlan0'.

The next question is about local network access from the Raspberry Pi to your LAN. If you don't need local access for services such as NFS shares, choose 'No'.

After reviewing the firewall rule script, run it to update the iptables rules.

You should now be able to connect to the new wireless network ("Pi3-AP" in our example) using the passphrase configured in /etc/hostapd/hostapd.conf

Traffic will now be forwarded from WiFi clients through the VPN tunnel. If you disable VPN via the management web page, traffic from WiFi clients will be forwarded via your normal internet connection instead.
