The VPN Client Gateway status monitor is a python script that monitors the status of the openvpn service, the state of the current VPN connection, and statistics related to the current VPN connection. It also monitors CPU temperature, CPU load, memory usage, DNS status, and internet connection status. It writes this information to a JSON file that can be read by other programs. The status file is updated periodically (every 5 seconds by default).

The status monitor interacts with the management interface of openvpn to gather state and statistic information. The management interface is enabled via the `management` directive in the openvpn configuration file. To use the status monitor, first add this directive to `/etc/openvpn/server.conf`:

`sudo nano /etc/openvpn/server.conf`

add the following line:

`management 0.0.0.0 7505`

Save the file and restart the openvpn service:

`sudo service openvpn restart`

The management interface should now be listening on port 7505. You can test it with the `nc` command:

`nc localhost 7505`

You should now be connected to the management interface. It accepts a number of commands including `state` and `status`. Try these commands and observe the response. To exit the management interface, use the command `quit` or `exit`

The status monitor uses the `dig` program to test DNS lookups, this program is part of the `dnsutils` package:

`sudo apt install -y dnsutils`

The status monitor script and its systemd unit file are included with the project files. You can find them in the `vpncgw_monitor` folder. To set up the status monitor script as a service, copy the script to the `/usr/local/bin` directory:

`sudo cp vpncgw_status_monitor.py /usr/local/bin`

now copy the systemd unit file to the appropriate location:

`sudo cp vpncgw_status_monitor.service /etc/systemd/system`

set the permissions on the unit file:

`sudo chmod 644 /etc/systemd/system/vpncgw_status_monitor.service`

to enable the service, issue the following commands:

```
sudo systemctl daemon-reload
sudo systemctl enable vpncgw_monitor.service
sudo service vpncgw_monitor start
```

The status monitor will automatically start on boot, and you can control it using the standard service commands, e.g.:

```
sudo service vpncgw_monitor stop
sudo service vpncgw_monitor start
sudo service vpncgw_monitor status
```

The status monitor will write to the file `/tmp/vpncgw_status.json`.

A simple web page that displays the contents of the status file is included with the project, you can access it via the url:
http://10.1.2.50/vpncgw_status.html





