In some instances you may wish to disable VPN so that traffic for your devices is routed via your normal ISP internet connection rather than via your VPN connection. There are two ways to accomplish this using the VPN Client Gateway; the first is to use the Disable / Enable VPN button on the Admin view, and the second is to define a special vpnserver entry in the file 'vpnservers.xml'.
Here is an example of the latter method:

I live in Canada. Let's say that when watching Canadian media, I want that traffic streamed via my regular ISP internet connection instead of via VPN. To allow this, I'll define the following vpnserver in vpnservers.xml:

```
<vpnserver> 
    <servername>none</servername> 
    <countryname>Canada</countryname> 
    <regionname>no VPN</regionname> 
</vpnserver> 
```
<i>*Note that the servername <b>none</b> is a special keyword that tells the VPN Client Gateway to stop the VPN service and forward traffic via your normal ISP connection.</i>

Then I'll include this server in the basicvpnservers list:

```
<basicvpnservers> 
        <servername>none</servername> 
        <servername>us-seattle.privateinternetaccess.com</servername> 
        <servername>uk-london.privateinternetaccess.com</servername> 
        <servername>sweden.privateinternetaccess.com</servername> 
        <servername>france.privateinternetaccess.com</servername> 
        <servername>germany.privateinternetaccess.com</servername> 
        <servername>swiss.privateinternetaccess.com</servername> 
        <servername>nl.privateinternetaccess.com</servername> 
        <servername>hk.privateinternetaccess.com</servername> 
</basicvpnservers> 
```

Now my VPN Gateway management page looks like this:

![](https://gist.github.com/mr-canoehead/09fe6f467f0d080862afd8802045e302/raw/43be712d4fef3918db22225f64500251ba387ab3/basic_view_2.png)

When I click on the Canadian flag, the VPN Client Gateway stops the VPN service and forwards traffic via my normal ISP internet connection:

![](https://gist.github.com/mr-canoehead/09fe6f467f0d080862afd8802045e302/raw/43be712d4fef3918db22225f64500251ba387ab3/basic_view_3.png)

When a different VPN server is selected, the VPN service will be restarted and traffic will be forwarded through it.