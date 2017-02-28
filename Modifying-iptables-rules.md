A firewall rules template is included with the project files:

`vpn_client_gateway/fw/fw-template`

If you make changes to this file you'll need to apply the changes to your system. The recommended method is to run the firewall configuration script:

`vpn_client_gateway/fw/fw-config`

The configuration script will load and save the firewall rules so that they persist across reboots.

If you need to clear all firewall rules, use the following script:

`vpn_client_gateway/fw/fw-allow-all`

This script will delete all existing firewall rules and reset the default policy for the INPUT, OUTPUT, and FORWARD chains to ACCEPT.
