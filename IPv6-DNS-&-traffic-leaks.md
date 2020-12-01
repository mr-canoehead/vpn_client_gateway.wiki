When IPv6 is enabled on the main network router it will send out IPv6 router advertisements. IPv6-aware applications running on client devices may then attempt to use IPv6 to communicate instead of IPv4, effectively bypassing the VPN Client Gateway. There are a few ways to prevent these IPv6 traffic leaks and force clients to communicate using IPv4 via the VPN Client Gateway, I have tried the following methods with success:

- block Internet access for the client devices on the main network router (e.g. Access Restrictions/Parental Control)
- disable IPv6 on the main network router
- connect the devices to a dedicated WiFi network hosted by the VPN Client Gateway server

#### Blocking Internet access for client devices
On my network I have blocked Internet access for my smartphone and Chromecast; they can only access the Internet via the VPN Client Gateway. Any IPv6-aware applications running on these devices will fail to connect using IPv6 and will revert to using IPv4 which will route them through the gateway. This method requires admin access to your main network router in order to set up the per-device access restrictions.

#### Disabling IPv6 on the main network router
This is the simplest method I have tried, but it affects all devices on the network and requires admin access to the main network router.

#### Dedicated WiFi network
Setting up a dedicated WiFi network on the VPN Client Gateway is fairly straightforward, instructions for accomplishing this are included in the project Wiki: [Configuring the Pi as a WiFi Access Point](https://github.com/mr-canoehead/vpn_client_gateway/wiki/Configuring-the-Pi-as-a-WiFi-Access-Point)

Internet traffic for all client devices connected to the dedicated WiFi network is routed through the VPN Client Gateway. This may be the best option if you do not have admin access to the main network router.

