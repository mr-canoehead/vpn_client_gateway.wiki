The set of iptables rules supplied with this document were generated using <b>Firewall Builder</b>. If you need to make changes to the firewall rules, you can use this application to do so. The application can be downloaded from [www.fwbuilder.org](www.fwbuilder.org). The Firewall Builder project file is included in the files distributed with this document (vpn_client_gw.fwb). Here is a screenshot taken from Firewall Builder showing how the rules are organized in a grid type view:

![](https://cloud.githubusercontent.com/assets/10369989/6771628/ad69f71c-d0a0-11e4-992a-61e21687c071.png)

After making your rule changes, you will need to compile the firewall rules and deploy them to the Pi. Once the rules are updated on the Pi, save the new iptables so that they will be loaded at boot time:

<code>sudo su -c 'iptables-save > /etc/iptables/rules.v4'</code>