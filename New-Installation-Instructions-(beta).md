<img src="https://cloud.githubusercontent.com/assets/10369989/6789777/2b9926d4-d160-11e4-839f-c8ad7c389475.png" alt="warning" width="30"> <i>These installation instructions are for an upcoming release of the VPN Client Gateway, and should not be used for the current release. They were tested using Raspbian Stretch Lite 2018-10-09.</i>

## Initial setup
There is no change to the initial setup instructions; follow the existing installation guide, stopping at Part 3 (Install web server, php, and web page files). This is where the new installation procedure diverges.

## OpenVPN management interface
The status monitor script queries status information via the OpenVPN management interface. To enable the management interface, add the `management` directive to the openvpn config file. Edit the configuration file:

`sudo nano /etc/openvpn/server.conf`

add the following line:

`management 0.0.0.0 7505`

Now restart the openvpn service:

`sudo service openvpn restart`

The management interface should now be active, you can test it using netcat:

`nc localhost 7505`

Try the `state` and `status` commands. To exit the management interface, use `exit` or `quit` (the command to terminate the session changes depending on openvpn's state for some reason).

Make sure you don't leave any management interface sessions open as it only supports one session at a time; any other concurrent connection attempts will block (including the status monitor script).

## sudo permissions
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

## dnsutils
The status monitor script uses the `dig` command to test DNS queries, `dig` is included in the `dnsutils` package:

`sudo apt install -y dnsutils`

## Web server
The new release uses `nginx` due to its built-in support for WebSockets:

`sudo apt install -y nginx`

Install the project's web page files:

`sudo cp -R vpn_client_gateway-flask_app/www/* /var/www/html`

Install the nginx site configuration file:

`sudo cp vpn_client_gateway-flask_app/config/vpncgw.conf  /etc/nginx/sites-available`

To enable the website, create a link to the site configuration file:

`sudo ln -s /etc/nginx/sites-available/vpncgw.conf /etc/nginx/sites-enabled/vpncgw.conf`

Remove the existing link to the default site (it conflicts with the VPN Client Gateway):

`sudo rm /etc/nginx/sites-enabled/default`

Restart the nginx service:

`sudo service nginx restart`

## Application server
The VPN Client Gateway application is now a Python Flask app that is served by Gunicorn 'Green Unicorn' (a WSGI HTTP server).

Install the Python package installation tool:

`sudo apt install -y python-pip`

Install the system monitoring package:

`sudo pip install psutil`

Install the `lxml` XML toolkit:

prerequisites:

`sudo apt-get install libxml2-dev libxslt-dev python-dev`

toolkit:

`sudo pip install lxml`

<img src="https://cloud.githubusercontent.com/assets/10369989/6789777/2b9926d4-d160-11e4-839f-c8ad7c389475.png" alt="warning" width="30"> <i>Note: this command may take up to 15 minutes to finish, be patient!</i>

Install the Gunicorn 'Green Unicorn' WSGI HTTP server:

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

`sudo cp -R vpn_client_gateway-flask_app/application/* /opt/vpncgw`

Install the systemd unit file for the VPN Client Gateway application:

`sudo cp vpn_client_gateway-flask_app/config/vpncgw.service /etc/systemd/system`

Reload the systemd manager config to pick up the change:

`sudo systemctl daemon-reload`

Enable the new service:

`sudo systemctl enable vpncgw`

Start the VPN Client Gateway service:

`sudo service vpncgw start`

The VPN Client Gateway should now be up and running. To access it, point your web browser to the server's url, e.g.:

`http://10.1.2.50`
