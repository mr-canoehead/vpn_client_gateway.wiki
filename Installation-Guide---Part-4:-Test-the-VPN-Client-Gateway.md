<img src="https://cloud.githubusercontent.com/assets/10369989/6789777/2b9926d4-d160-11e4-839f-c8ad7c389475.png" alt="warning" width="30"> <i>Contributors: please read the [Code Freeze Notice](https://github.com/mr-canoehead/vpn_client_gateway/wiki/Code-Freeze-Notice)!</i>

On a client device (tablet or PC) set the gateway and DNS server to the IP address of the Pi, e.g. 10.1.2.50
Open a browser and access the following URL:

[http://ip2location.com](http://ip2location.com)

Review the location information table, in particular the Country and Region/City values. They should show that you are connecting from the U.S.. Here is a sample from my setup:

![](https://cloud.githubusercontent.com/assets/10369989/6771310/494ae428-d099-11e4-86f4-35837f10e7f6.png)

Select a new VPN server and then refresh the ip2location.com page. The page should update to display your new IP geo-location.

*Note: it may take several seconds for the vpn client to reconnect to the new location.
