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
static domain_name_servers=10.1.2.1
```

<h2>Configure the wireless network interface</h2>

We need to assign a static IP address to the wlan0 interface. This can be done via an interface file in /etc/network/interfaces.d/

Create a new interface file:

`sudo nano /etc/network/interfaces.d/wlan0`

Add the static IP address, network, etc. as shown in the following example, modifying them to suit your network. Note that the network and IP addresses must be different from your existing network.

```
allow-hotplug wlan0
iface wlan0 inet static
	address 10.1.3.1
	netmask 255.255.255.0
	network 10.1.3.0
	broadcast 10.1.3.255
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

An example 2.4GHz configuration file is show below. Be sure to change the passphrase. You can also modify the SSID and channel number if needed. Change the country_code setting to match your region:


#### Example 2.4GHz hostapd configuration file

```
country_code=US

ssid=RPi-vpncgw
wpa_passphrase=mypassword

interface=wlan0
hw_mode=g
wmm_enabled=1
channel=1

wpa=2
wpa_key_mgmt=WPA-PSK
rsn_pairwise=CCMP
```
#### Example 5GHz hostapd configuration file

```
country_code=US
ssid=RPi-vpncgw
interface=wlan0
driver=nl80211
wpa=2
wpa_key_mgmt=WPA-PSK
rsn_pairwise=CCMP
wpa_passphrase=mypassword
macaddr_acl=0
hw_mode=a
wmm_enabled=1

# 802.11n settings
ieee80211n=1
require_ht=1
ht_capab=[MAX-AMSDU-3839][HT40+][SHORT-GI-20][SHORT-GI-40][DSSS_CCK-40]

# 802.11ac settings
ieee80211ac=1
require_vht=1
ieee80211d=1
ieee80211h=1
vht_capab=[SHORT-GI-80]
vht_oper_chwidth=1
channel=36
#channel=100
#channel=149
```



We need to tell hostapd where to find the configuration file:

`sudo nano /etc/default/hostapd`

Find the line `#DAEMON_CONF=""` and replace it with `DAEMON_CONF="/etc/hostapd/hostapd.conf"`

Unmask and enable the `hostapd` service:

```
sudo systemctl unmask hostapd
sudo systemctl enable hostapd
```


<h2>Configure dnsmasq</h2>

The <b>dnsmasq</b> service will manage address assignment for the wireless access point. Create a dnsmasq configuration file for the wireless network:

`sudo nano /etc/dnsmasq.d/wifi_ap.conf`

The contents should be:

```
interface=wlan0
no-dhcp-interface=eth0
dhcp-range=10.1.3.100,10.1.3.150,24h
```

* Note that your ethernet interface may not be named 'eth0' if "Predictable Network Interface Names" is enabled on your Pi.

That's it, now reboot your Pi:

`sudo reboot`

<img src="https://cloud.githubusercontent.com/assets/10369989/6789777/2b9926d4-d160-11e4-839f-c8ad7c389475.png" alt="warning" width="30"> <i>Note: you will not be able to connect to the new wireless network until you configure the firewall to allow wireless network traffic</i>

<h2>Configure the firewall</b>

Check the VPN Client Gateway management web page to verify that VPN is enabled.

Run the firewall configuration script which is included with the project files:

`./vpn_client_gateway/fw/fw-config`

Choose "Configure the firewall rules"

When prompted to choose your Primary LAN interface, select the ethernet interface 'eth0'.

The script will then ask if you want the VPN Client Gateway to forward traffic for other LAN interfaces. Choose "Yes".

When prompted to choose an additional LAN interface, select 'wlan0'.

The next question is about local network access from the Raspberry Pi to your LAN. If you don't need local access for services such as NFS shares, choose 'No'.

After reviewing the firewall rule script, run it to update the iptables rules.

You should now be able to connect to the new wireless network ("RPi-vpncgw" in our example) using the passphrase configured in /etc/hostapd/hostapd.conf

Traffic will now be forwarded from WiFi clients through the VPN tunnel. If you disable VPN via the management web page, traffic from WiFi clients will be forwarded via your normal internet connection instead.
