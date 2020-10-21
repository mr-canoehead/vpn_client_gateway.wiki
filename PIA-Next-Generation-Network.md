<img src="https://gist.github.com/mr-canoehead/09fe6f467f0d080862afd8802045e302/raw/43be712d4fef3918db22225f64500251ba387ab3/warn.png" alt="warning" width="30">  Private Internet Access is migrating to their new Next Generation Network servers. The legacy servers will be decommissioned on Oct 31 2020. To continue using your existing VPN Client Gateway system with PIA you'll need to patch your system by following the instructions on this page. Ignore these instructions for new installations; the repository has already been updated with the new server list.

### Download the latest project code
The repository has been updated to include the new PIA server list. Use `git` to download it:

```
sudo apt install -y git
git clone https://github.com/mr-canoehead/vpn_client_gateway.git
```

### Copy the new server configuration files
To patch your system, copy the modified files:

`sudo cp vpn_client_gateway/application/{countryflags.xml,vpnservers.xml} /opt/vpncgw`

### Edit your OpenVPN client configuration
To update your OpenVPN client configuration with one of the new PIA servers, edit the configuration file:

`sudo nano /etc/openvpn/client/vpncgw.conf`

Change the `remote` server to one of the new servers listed in `/opt/vpncgw/vpnservers.xml`, e.g.:

`remote us-siliconvalley.privacy.network 1198`

### Reboot the server

`sudo reboot`

Your system will now use the new PIA Next Generation Network servers.
