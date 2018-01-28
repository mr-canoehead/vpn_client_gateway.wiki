<h3>The problem</h3>
On some networks IPv6 may cause DNS/traffic leaks resulting in issues with geospoofing and privacy. Some applications such as Youtube now attempt to connect to servers via IPv6 rather than IPv4. On networks supporting IPv6 these connections may be forwarded by the main network router instead of by the VPN Client Gateway.

<h3>Symptoms</h3>
I have experienced this problem when switching countries with the VPN Client Gateway on some networks: even though I have switched to a different country, the titles I expect to be available don't show up. Similarly with Youtube, geo-blocked content remains geo-blocked.
<h3>Workaround</h3>
We need a way to prevent IPv6 DNS/traffic from being handled by the main network router. There are a couple of options that I am aware of:

- Disable IPv6 on the client device (possible for Windows, OS X, and rooted Android devices)
- Disable IPv6 on the main network router

I have successfully used the second approach. On my particular router (a Telus-provided Actiontec), I went into Advanced Setup -> IPv6 LAN Settings and set the IPv6 LAN Connection Type to 'Disabled'. With IPv6 disabled, all IPv6 connection attempts will fail and the apps will fall back to using IPv4 which will be forwarded via the VPN Client Gateway.

After making this change, I had no further issues with switching countries and watching previously geo-blocked content on Youtube.

If you are aware of a better solution to this issue (disabling IPv6 is a rather extreme measure), please let me know so that I can try it out and update the wiki. The long term solution is to configure OpenVPN using IPv6 tunnels, but this is not yet supported by most VPN providers.