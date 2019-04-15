On a client device (tablet or PC) set the gateway and DNS server to the IP address of the Pi, e.g. 10.1.2.50
Open a browser and access the following URL:

[http://ip2location.com](http://ip2location.com)

Review the location information table, in particular the Country and Region/City values. They should show that you are connecting from the U.S.. Here is a sample from my setup:

![](https://gist.github.com/mr-canoehead/09fe6f467f0d080862afd8802045e302/raw/43be712d4fef3918db22225f64500251ba387ab3/ip_location.png)

Select a new VPN server and then refresh the ip2location.com page. The page should update to display your new IP geo-location.

*Note: it may take several seconds for the vpn client to reconnect to the new location.
