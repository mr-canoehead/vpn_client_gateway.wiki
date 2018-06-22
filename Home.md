<img src="https://cloud.githubusercontent.com/assets/10369989/6789777/2b9926d4-d160-11e4-839f-c8ad7c389475.png" alt="warning" width="30"> <i>Contributors: please read the [Code Freeze Notice](https://github.com/mr-canoehead/vpn_client_gateway/wiki/Code-Freeze-Notice)!</i>

# Introduction

Most VPN service providers offer several servers to connect to around the world. When I first started using a VPN I configured OpenVPN on my main home network router. To change which VPN server I was connecting to I'd edit the OpenVPN server setting on the router admin page and restart the service.

To simplify the process of switching servers I developed a set of web pages and scripts to allow me to change the VPN server just by opening a web page and clicking on a country flag. This solution worked well, but as it was implemented using optware packages on a router running Tomato firmware it wasn't a very portable solution; anyone who wanted this functionality would have to purchase a router that supports open source firmware.

After a recent router upgrade I decided to port the solution to the Raspberry Pi which offers a much better development environment and much lower cost than a router. The new version is easy to set up and has an improved user interface; I can set it up for friends and family who may not have much technical knowledge.

Using this guide and the associated files you can set up your own VPN client gateway running on a Raspberry Pi.

Note: to date this solution has been tested with the following VPN providers:
 - Private Internet Access
 - Mullvad
 - PureVPN
 - Newshosting
 - NordVPN

It could be modified to work with other providers supporting openvpn service, but that is beyond the scope of this guide.

## Requirements

+ Raspberry Pi B, B+, or 2B
+ VPN account (Private Internet Access, Mullvad, PureVPN, Newshosting VPN, or NordVPN)
+ 8GB (suggested minimum) SD card
+ Raspbian operating system image
+ USB keyboard

<hr>

[Proceed to the Installation Guide](https://github.com/mr-canoehead/vpn_client_gateway/wiki/Installation-Guide)