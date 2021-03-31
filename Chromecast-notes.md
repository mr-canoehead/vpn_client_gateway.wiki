<h1>Using a Chromecast with the VPN Client Gateway</h1>
<p align="center"><img src="https://gist.github.com/mr-canoehead/09fe6f467f0d080862afd8802045e302/raw/43be712d4fef3918db22225f64500251ba387ab3/chromecast.JPG"  width="300"></p>

<img src="https://gist.github.com/mr-canoehead/09fe6f467f0d080862afd8802045e302/raw/43be712d4fef3918db22225f64500251ba387ab3/warn.png" alt="warning" width="30"> <i>Note: some content providers, including Netflix, are now blocking access via VPN.</i>

The Chromecast is an inexpensive media streaming device that allows you to watch Netflix, Prime Video, YouTube, and other content on your HDTV. Unlike other streaming devices it does not have a user interface; instead, you use another device (smartphone, tablet, etc.) to "cast" content to the Chromecast for display on the TV. It is simple to use in a typical setup, but for our purposes there are a few issues that make using the Chromecast a bit more complicated:

* There is no way to modify the network settings on the Chromecast directly; it gets DNS and router/gateway settings via DHCP
* The Chromecast and the casting device (smartphone, tablet etc.) must be kept in sync with respect to which media content library they are streaming
* Exiting an application on the Chromecast cannot be done explicitly. Some apps (e.g. Netflix) may not exit when you stop casting, while others (e.g. YouTube, iPlayer) do exit

The following are some potential workarounds for these issues.
<h2>Chromecast network settings</h2>
In order to watch content from other countries we need the Chromecast (and the casting device) to use the VPN Client Gateway as its DNS and router/gateway. Here are a couple of options for accomplishing this:
<h3>Dedicated wireless network</h3>

You can configure the VPN Client Gateway server as a wireless access point; Internet traffic for any clients connected to this dedicated WiFi network will be routed via the VPN tunnel. Refer to [Configuring the Pi as a WiFi Access Point](https://github.com/mr-canoehead/vpn_client_gateway/wiki/Configuring-the-Pi-as-a-WiFi-Access-Point) for instructions.

<h3>Dnsmasq custom configuration</h3>

If your main network router is running open source firmware such as DD-WRT, ASUS Merlin, or AdvancedTomato, then you can use the <b>Dnsmasq custom configuration</b> setting to override the DNS and router values assigned to your Chromecast and casting device. I have successfully used this method on my network with a Chromecast and an Android phone. An example follows, the two MAC addresses correspond to my Chromecast and my Android smartphone. The IP address 10.1.2.50 is the address of my VPN Client Gateway.

Dnsmasq Custom Configuration:
```
dhcp-host=6B:ED:F8:A4:B2:11,set:vpngateway
dhcp-host=12:B8:5D:2A:3B:CD,set:vpngateway
dhcp-option=tag:vpngateway,option:dns-server,10.1.2.50
dhcp-option=tag:vpngateway,option:router,10.1.2.50
```
When either device makes a DHCP request the standard DNS and router values are replaced with the IP address of my VPN Client Gateway. To prevent IPv6 leaks for these devices I block their internet access via the admin page on my router; the only way they can access the internet is via the VPN Client Gateway.

<h2>Keeping the Chromecast and casting device in sync</h2>
The Chromecast and casting device need to be viewing the same media content library. To keep them in sync, use the following procedure when switching VPN servers:

1. Stop casting in the media app on the casting device
2. Close the media app on the casting device (on Android devices, click the 'Recent apps' button on the navigation bar and swipe the app left or right)
3. Reboot the Chromecast (if it's not on the 'home' screen)
4. Use the management web page to select a new VPN server
5. Start the media app on the casting device and start casting.

Note: when switching countries you may need to clear the application cache on the streaming device (I have to do this with the Netflix app) When using Prime Video I simply use the 'swipe down' gesture, the app automatically refreshes its library.