<img src="https://cloud.githubusercontent.com/assets/10369989/6789777/2b9926d4-d160-11e4-839f-c8ad7c389475.png" alt="warning" width="30"> <i>These installation instructions are for an upcoming release of the VPN Client Gateway, and should not be used for the current release. They were tested using Raspbian Stretch Lite 2018-06-27.</i>

### Initial setup
There is no change to the initial setup instructions; follow the existing installation guide, stopping at Part 3 (Install web server, php, and web page files). This is where the new installation procedure diverges.

### Management interface
For the new status monitor we need to enable the openvpn management interface. This is done by adding the `management` directive to the openvpn config file. Edit `/etc/openvpn/server.conf` and add the following line:

`management 0.0.0.0 7505`


Now restart the openvpn service:

`sudo service openvpn restart`

The management interface should now be active, you can test it using netcat:

`nc localhost 7505`

Try the `state` and `status` commands. To exit the management interface, use `exit` or `quit` (the command to terminate the session changes depending on openvpn's state for some reason).

Make sure you don't leave any management interface sessions open as it only supports one session at a time; any other concurrent connection attempts will block (including the status monitor script).

### sudo permissions
The application needs permission to perform various tasks such as managing the openvpn service. These permissions are granted by creating a sudoers file:

`sudo nano /etc/sudoers.d/sudoers`

The contents should be:

```
www-data ALL=(root) NOPASSWD: /usr/sbin/service
www-data ALL=(root) NOPASSWD: /usr/bin/tail
www-data ALL=(root) NOPASSWD: /usr/sbin/update-rc.d
www-data ALL=(root) NOPASSWD: /sbin/shutdown
www-data ALL=(root) NOPASSWD: /sbin/iptables
www-data ALL=(root) NOPASSWD: /sbin/iptables-save
www-data ALL=(root) NOPASSWD: /bin/su
```

### dnsutils
The status monitor script uses the `dig` command to test DNS queries, `dig` is included in the `dnsutils` package:

`sudo apt install -y dnsutils`

### Web server
The new release uses `nginx` due to its built-in support for WebSockets:

`sudo apt install -y nginx`

Install the project's web page files:

`sudo tar -xvf htmlfiles.tgz -C /var/www/html`

Create the nginx site configuration file:

`sudo nano /etc/nginx/sites-available/vpncgw.conf`

The contents should be as follows:

```
server {
        listen       80;
        server_name  vpncgw;
        #access_log   logs/vpncgw;

	# serve static files
        location / {
                root  /var/www/html;
            }
        location /vpncgw.ajax {
                proxy_pass      http://127.0.0.1:8000;
        }
        location /socket.io {
                include proxy_params;
                proxy_http_version 1.1;
                proxy_buffering off;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection "Upgrade";
                proxy_pass http://127.0.0.1:8000/socket.io;
        }
}
```

To enable the site, create a link to the site configuration file:

`sudo ln -s /etc/nginx/sites-available/vpncgw.conf /etc/nginx/sites-enabled/vpncgw.conf`

Remove the existing link to the default site (it conflicts with the VPN Client Gateway):

`sudo rm /etc/nginx/sites-enabled/default`

Restart the nginx service:

`sudo service nginx restart`

## Application server
The VPN Client Gateway application is now a Python Flask app that is served by Gunicorn ( a WSGI HTTP server).

Install the Python package installation tool:

`sudo apt install -y python-pip`

Install the system monitoring package:

`sudo pip install psutil`

Install the Gunicorn WSGI server:

`sudo apt install -y gunicorn`

Install async workers for Gunicorn:

`sudo pip install eventlet`

Install Flask, a Python microframework:

`sudo pip install Flask`

Install SocketIO:

`sudo pip install flask-socketio`

Create the application directory:

`sudo mkdir /opt/vpncgw`

Change ownership of the directory to www-data:

`sudo chown -R www-data:www-data /opt/vpncgw`

Install the VPN Client Gateway application files:

`sudo tar -xvf optfiles.tgz -C /opt/vpncgw`

Create the systemd unit file for the VPN Client Gateway application:

`sudo nano /etc/systemd/system/vpncgw.service`

The contents should be:
```
[Unit]
Description = VPN Client Gateway
After = network.target

[Service]
PermissionsStartOnly = true
PIDFile = /run/vpncgw/vpncgw.pid
User = www-data
Group = www-data
WorkingDirectory = /opt/vpncgw
ExecStartPre = /bin/mkdir /run/vpncgw
ExecStartPre = /bin/chown -R www-data:www-data /run/vpncgw
ExecStart = /usr/bin/env gunicorn vpncgw:application --worker-class eventlet -w 1 -b 0.0.0.0:8000 --pid /run/vpncgw/vpncgw.pid
# make an ajax request to kick-start the status updater thread
ExecStartPost = /opt/vpncgw/ajax_request.sh
ExecReload = /bin/kill -s HUP $MAINPID
ExecStop = /bin/kill -s TERM $MAINPID
ExecStopPost = /bin/rm -rf /run/vpncgw
PrivateTmp = true

[Install]
WantedBy = multi-user.target
```
### Activate the new service

Reload the systemd manager config:

`sudo systemctl daemon-reload`

Enable the new service:

`sudo systemctl enable vpncgw`

Start the service:

`sudo service vpncgw start`

The VPN Client Gateway should now be up and running. To access it, point your web browser to the server's url, e.g.:

`http://10.1.2.50`
