### <img src="https://gist.github.com/mr-canoehead/09fe6f467f0d080862afd8802045e302/raw/43be712d4fef3918db22225f64500251ba387ab3/warn.png" alt="warning" width="30"> Private Internet Access is migrating to their new Next Generation Network servers. The legacy servers will be decommissioned on Oct 31 2020. To continue using your existing VPN Client Gateway system with PIA you'll need to patch your system by following the instructions on the page [PIA Next Generation Network](https://github.com/mr-canoehead/vpn_client_gateway/wiki/PIA-Next-Generation-Network).

# Introduction

Most VPN service providers offer several servers to connect to around the world. When I first started using a VPN I configured OpenVPN on my main home network router. To change which VPN server I was connecting to I'd edit the OpenVPN server setting on the router admin page and restart the service.

To simplify the process of switching servers I developed a set of web pages and scripts to allow me to change the VPN server just by opening a web page and clicking on a country flag. This solution worked well, but as it was implemented using optware packages on a router running Tomato firmware it wasn't a very portable solution; anyone who wanted this functionality would have to purchase a router that supports open source firmware.

After a recent router upgrade I decided to port the solution to the Raspberry Pi which offers a much better development environment and much lower cost than a router. The new version is easy to set up and has an improved user interface; I can set it up for friends and family who may not have much technical knowledge.

Using this guide and the associated files you can set up your own VPN client gateway running on a Raspberry Pi.

Refer to the [Example implementation](https://github.com/mr-canoehead/vpn_client_gateway/wiki/Example-implementation) page to see a diagram of how the VPN Client Gateway can be implemented in a home network.

Note: to date this solution has been tested with the following VPN providers:
 - Private Internet Access
 - ExpressVPN
 - Surfshark
 - Mullvad
 - PureVPN
 - PrivadoVPN
 - NordVPN

It could be modified to work with other providers supporting openvpn service, but that is beyond the scope of this guide.

## Requirements

+ Raspberry Pi model B, B+, 2B, 3B, 3B+, or 4B
+ VPN account (Private Internet Access, ExpressVPN, Surfshark, Mullvad, PureVPN, PrivadoVPN, or NordVPN)
+ 8GB (suggested minimum) SD card
+ Raspberry Pi OS Lite operating system image
+ USB keyboard

<hr>

[Proceed to the Installation Guide](https://github.com/mr-canoehead/vpn_client_gateway/wiki/Installation-Guide)