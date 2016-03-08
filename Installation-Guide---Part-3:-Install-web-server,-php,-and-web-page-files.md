In this section of the guide, we'll install and configure the webserver and related services to allow
switching between VPN servers via a web page.
<h2>Install the web server</h2>
We'll use the <b>lighttpd</b> web server for this project:

`sudo apt-get install -y lighttpd`

Configure the web server root folder:

<code>sudo nano /etc/lighttpd/lighttpd.conf</code>

Change the server.document-root setting as follows:

```
server.document-root        = "/var/www"
```

In order to run scripts via the web server, we'll use php:

`sudo apt-get install -y php5-common php5-cgi php5 php5-curl`

Enable the php CGI module in lighttpd:

`sudo lighty-enable-mod fastcgi-php`

then force lighttpd to reload its configuration:

`sudo service lighttpd force-reload`


<h2>Change web root folder permissions</h2>
We now need to set permissions on the /var/www directory.

Change the directory owner and group:

`sudo chown www-data:www-data /var/www`

allow the group to write to the directory:

`sudo chmod 775 /var/www`

Add the pi user to the www-data group:

`sudo usermod -a -G www-data pi`

Now log out and log back in to pick up the group permissions.

<img src="https://cloud.githubusercontent.com/assets/10369989/6789777/2b9926d4-d160-11e4-839f-c8ad7c389475.png" alt="warning" width="30"> <i>Note: if you don't log out and log back in to pick up the new group permissions, you'll encounter errors in subsequent operations.</i>

<h2>Test web server and php installation</h2>
To test the lighttpd and php installation, we'll create a simple php script that displays the php system info:

`nano /var/www/phpinfo.php`

The file contents should be as follows:
```
<?php
phpinfo();
?>
```
Now we can try to run this script from a web browser on a PC. To call the script, enter the following
url:

http://10.1.2.50/phpinfo.php

of course changing the IP address to the address of your Pi.
The web page should update and display the php system info, similar to this:

![](https://cloud.githubusercontent.com/assets/10369989/6771304/21e46f26-d099-11e4-83fe-ae6b70b97932.png)


<h2>Add www-data user permissions</h2>
Some functions require the www-data user to be able to run commands as root. We'll grant this
permission using the sudoers file.

Edit the file /etc/sudoers.d/sudoers:

`sudo nano /etc/sudoers.d/sudoers`

Add the following lines:
```
www-data ALL=(root) NOPASSWD: /usr/sbin/service
www-data ALL=(root) NOPASSWD: /usr/sbin/update-rc.d 
www-data ALL=(root) NOPASSWD: /sbin/shutdown
www-data ALL=(root) NOPASSWD: /sbin/iptables 
www-data ALL=(root) NOPASSWD: /sbin/iptables-save 
www-data ALL=(root) NOPASSWD: /bin/su 
```

<h2>Install VPN gateway management web page files</h2>
Extract the vpn_client_gw_www.tar.gz file to /var/www:

<code>tar -xvf vpn_client_gw_www.tar.gz -C /var/www/</code>

Change ownership of the vpnmgmt directory:

<code>sudo chown www-data:www-data /var/www/vpnmgmt</code>

That concludes the installation process, you should now be able to access the VPN client gateway management page by accessing the url http://10.1.2.50 (replacing the IP address with the address of your Pi). You should see the following web page:

![](https://cloud.githubusercontent.com/assets/10369989/6771309/3a1ce5be-d099-11e4-9d7f-8817893a3caf.png)

<i>*Note: the list of vpn servers can be customized, please refer to [Additional Information: Modifying the list of VPN servers](https://github.com/mr-canoehead/vpn_client_gateway/wiki/Modifying-the-list-of-VPN-servers)</i>

<hr>
[Proceed to Part 4: Test the VPN Client Gateway](https://github.com/mr-canoehead/vpn_client_gateway/wiki/Installation-Guide---Part-4:-Test-the-VPN-Client-Gateway)