The VPN Client Gateway application spawns a status monitor thread that monitors the status of the openvpn service, the state of the current VPN connection, and statistics related to the current VPN connection. It also monitors CPU temperature, CPU load, memory usage, DNS status, and internet connection status. It writes this information to a JSON file that can be read by other programs:

`/run/vpncgw/vpncgw_status.json`

The status file is updated periodically (every 5 seconds by default). 

