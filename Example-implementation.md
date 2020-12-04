## VPN Client Gateway example implementation

This diagram shows an example implementation of the VPN Client Gateway. The configuration includes Pi-hole for blocking ads and trackers. The Raspberry Pi is also configured as a WiFi access point. Internet traffic for all devices connected its WiFi network is sent via the VPN tunnel.

Descriptions of the various components are included following the diagram.

<br>

<p align="center">
<img width="75%" padding="100px" src="https://gist.githubusercontent.com/mr-canoehead/ebcc33c3d4dc29876db886b488048ac7/raw/71d83db1ffdb09225205065f7d9318041c4c55be/vpncgw_example.svg">
</p>

<br>

### Raspberry Pi 4B (RPi)

The RPi has the VPN Client Gateway and Pi-hole systems installed. It is also configured as a WiFi access point. Its Ethernet LAN connection is configured with a static IP, and it communicates via the main router.
Its DNS setting changes depending on whether the VPN is enabled or disabled; when the VPN is enabled its DNS is set to the private DNS servers of the VPN provider. When the VPN is disabled (via the management web page) its DNS is set to a public DNS provider (e.g. Cloudflare or Google) or it is set to the main router’s IP address.

The RPi hosts a WiFi network (SSID: “RPi-vpncgw”), all Internet traffic on that WiFi network flows via the VPN tunnel when the VPN is enabled. If the VPN is disabled via the management web page Internet traffic for the WiFi network is sent via the main router.

### Main Router

The main router uses the RPi as its primary DNS in order to provide network-wide ad blocking via Pi-hole. Its secondary DNS is either Cloudflare/Google or the ISP’s DNS server; this secondary DNS is used in the event that Pi-hole on the RPi stops responding to queries for any reason.

### Desktop PC

The desktop PC is connected to the Ethernet LAN, its network settings are managed via DHCP; it communicates via the main router as with a regular network setup. Since the main router’s upstream DNS queries are handled by Pi-hole on the RPi, ads and trackers are blocked on the PC. All Internet traffic for the PC flows via the main router.

### Laptop

The laptop is connected to the main WiFi network (SSID: “Home”); it communicates via the main router as with a regular network setup. Since the main router’s upstream DNS queries are handled by Pi-hole on the RPi, ads and trackers are blocked on the laptop. All Internet traffic for the laptop flows via the main router.

### Game console

The game console is connected to the Ethernet LAN, its network settings are configured manually; its gateway and DNS are both set to the IP address of the RPi. It uses the RPi for name resolution and its traffic is managed by the VPN Client Gateway. All its Internet traffic flows via the VPN tunnel<sup>1<sup>.

### Smart TV

The smart TV is connected to the WiFi network hosted by the RPi (SSID: “RPi-vpncgw”). Its network settings are configured via DHCP. It uses the RPi for name resolution, its network traffic is managed by the VPN Client Gateway. All its Internet traffic flows via the VPN tunnel.

### Smartphone

The smartphone is connected to the WiFi network hosted by the RPi (SSID: “RPi-vpncgw”). Its network settings are configured via DHCP. It uses the RPi for name resolution, its network communication is managed by the VPN Client Gateway, and all its Internet traffic flows via the VPN tunnel.

As the smartphone is connected to the same WiFi network as the TV it can stream/cast media content to the TV.

<hr>

<sup>1</sup><i>Devices connected to the LAN and configured to use the VPN Client Gateway may attempt to communicate via the main router using IPv6 due to IPv6 router advertisements sent by the main router. Refer to the Wiki page [IPv6 DNS & traffic leaks](https://github.com/mr-canoehead/vpn_client_gateway/wiki/IPv6-DNS-&-traffic-leaks) for ways to mitigate these potential leaks.</i>