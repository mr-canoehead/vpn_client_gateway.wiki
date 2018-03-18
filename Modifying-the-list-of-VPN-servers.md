The VPN Gateway Management web page builds the table of available servers dynamically. The list of servers is read from the XML configuration file `/var/www/html/vpnmgmt/vpnservers.xml`

The section \<basicvpnservers\> contains the list of VPN servers that will be shown on the Basic view of the management web page.

You can change the order in which the servers are displayed by changing their order in this section. You can also remove servers and add additional ones to the basic view. Note that any servers added to this section must exist in the \<vpnservers\> section.

As an example, if we change \<basicvpnservers\> to this:
```
<basicvpnservers> 
        <servername>us-seattle.privateinternetaccess.com</servername> 
        <servername>uk-london.privateinternetaccess.com</servername> 
        <servername>germany.privateinternetaccess.com</servername> 
        <servername>ca-toronto.privateinternetaccess.com</servername> 
        <servername>us-texas.privateinternetaccess.com</servername> 
        <servername>us-california.privateinternetaccess.com</servername> 
</basicvpnservers>
```
the management web page now looks like this:

![](https://cloud.githubusercontent.com/assets/10369989/6771635/d36e2a14-d0a0-11e4-9933-c47b9e2fe972.png)