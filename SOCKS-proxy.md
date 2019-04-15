Many applications support the use of a SOCKS proxy. By implementing a SOCKS proxy on the VPN Client Gateway, we can tunnel network traffic for specific applications on a computer through the VPN Client Gateway while traffic for other applications on the same computer are handled by the main network router.

<h2>Install and configure the SOCKS proxy</h2>
For this configuration, we will use the Dante SOCKS server. Install the dante-server package:

<code>sudo apt-get install -y dante-server</code>

Modify /etc/danted.conf to match your network configuration. A sample danted.conf is shown below. Note that this example configuration allows all clients on the subnet 10.0.0.0 to connect to the proxy, and requires no user authentication. It is a very minimal configuration. For addition information regarding configuring the SOCKS proxy, refer to the [Dante configuration documentation.](https://www.inet.no/dante/doc/1.4.x/config/index.html)

```
# $Id: sockd.conf,v 1.43 2005/12/26 16:35:26 michaels Exp $
#
# A sample danted.conf
#
#

# the server will log both via syslog, to stdout and to /var/log/lotsoflogs
logoutput: syslog stdout /var/log/lotsoflogs
#logoutput: stderr

# The server will bind to the address 10.1.1.1, port 1080 and will only
# accept connections going to that address.
#internal: 10.1.1.1 port = 1080
# Alternatively, the interface name can be used instead of the address.
internal: eth0 port = 1080

# all outgoing connections from the server will use the tun0 network interface.
external: tun0

# list over acceptable methods, order of preference.
# A method not set here will never be selected.
#
# If the method field is not set in a rule, the global
# method is filled in for that rule.
#

# methods for socks-rules.
method: username none #rfc931

# methods for client-rules.
clientmethod: none

#
# An important section, pay attention.
#

# when doing something that can require privilege, it will use the
# userid:
user.privileged: proxy

# when running as usual, it will use the unprivileged userid of:
user.notprivileged: nobody

# If you compiled with libwrap support, what userid should it use
# when executing your libwrap commands?  "libwrap".
user.libwrap: nobody

# the "client" rules.  All our clients come from the net 10.0.0.0/8.
#

# This is identical to above, but allows clients without a rfc931 (ident)
# too.  In practise this means the socksserver will try to get a rfc931
# reply first (the above rule), if that fails, it tries this rule.
client pass {
	from: 10.0.0.0/8 port 1-65535 to: 0.0.0.0/0
}

# drop everyone else as soon as we can and log the connect, they are not
# on our net and have no business connecting to us.  This is the default
# but if you give the rule yourself, you can specify details.
client block {
	from: 0.0.0.0/0 to: 0.0.0.0/0
	log: connect error
}

# the rules controlling what clients are allowed what requests
#

# you probably don't want people connecting to loopback addresses,
# who knows what could happen then.
block {
	from: 0.0.0.0/0 to: 127.0.0.0/8
	log: connect error
}

# everyone from our internal network, 10.0.0.0/8 is allowed to use
# tcp and udp for everything else.
pass {
	from: 10.0.0.0/8 to: 0.0.0.0/0
	protocol: tcp udp
}

# last line, block everyone else.  This is the default but if you provide
# one  yourself you can specify your own logging/actions
block {
	from: 0.0.0.0/0 to: 0.0.0.0/0
	log: connect error
}
```

Restart the danted service:

<code>sudo service danted restart</code>

Check the logs to verify that the service started without errors:

<code>tail /var/log/lotsoflogs</code>

If you see an error regarding libc.so, do the following:

```
cd /lib/arm-linux-gnueabihf
ln -s libc.so.6 libc.so
```

Once the service is starting without errors, it is recommended that you disable error logging in /etc/danted.conf in order to reduce writes on the SD card.

<h2>Configure applications</h2>

Now that the proxy is up and running, you can configure applications to use it; in the SOCKS settings for each application, enter the IP address of the VPN Client Gateway as the SOCKS host with the port 1080 (the standard SOCKS5 port).

<h2>Usage notes</h2>
The VPN Client Gateway scripts do not manage the SOCKS proxy service or its configuration file. This means that if you disable VPN via the management web page, all SOCKS sessions will stop. The SOCKS server will not resume forwarding traffic until the VPN session is enabled.

<img src="https://gist.github.com/mr-canoehead/09fe6f467f0d080862afd8802045e302/raw/43be712d4fef3918db22225f64500251ba387ab3/warn.png" alt="warning" width="30"> <i>Warning: if you are using SOCKS to proxy P2P traffic (e.g. bittorrent), you <u>must</u> implement firewall rules to prevent leaks. Some router firmware (e.g. DD-WRT) have a "block all P2P protocols" option which makes this simple. Another possibility is to run your P2P software on a dedicated machine and block <u>all</u> internet access for that machine. Either of these methods will prevent P2P traffic from leaking onto your WAN in the event that the VPN session drops or is disabled manually.</i>