<h2>Prepare the SD card</h2>
The Raspberry Pi expects a boot loader and operating system on the SD card. In order to use the Pi, you must first install the operating system. For this implementation we’ll use Raspbian (a Debian build optimized for the Pi hardware). Download the Raspbian Stretch Lite (2017-08-16) image; links are provided at the following website:

[http://www.raspberrypi.org/downloads](http://www.raspberrypi.org/downloads)

<img src="https://cloud.githubusercontent.com/assets/10369989/6789777/2b9926d4-d160-11e4-839f-c8ad7c389475.png" alt="warning" width="30"> <i>Note: each new release of Raspbian introduces changes which may cause problems with the VPN Client Gateway installation procedure and could possibly break one or more scripts. This install guide has been updated and tested to work with the recent Raspbian Jessie Stretch (2017-08-16) release.</i>

Now we’ll write the disk image to the SD card. There are several tools that can be used to do this, e.g. flashnull and Win32DiskImager for Windows. This guide covers using the Linux <b>dd</b> utility. Care must be taken when using <b>dd</b> as it will overwrite any data on the target disk. You could potentially wipe out the data on your PC's hard drive. For additional guides on preparing SD cards for the Pi, visit the following web page:

[http://www.raspberrypi.org/documentation/installation/installing-images/](http://www.raspberrypi.org/documentation/installation/installing-images/)

<img src="https://cloud.githubusercontent.com/assets/10369989/6789777/2b9926d4-d160-11e4-839f-c8ad7c389475.png" alt="warning" width="30"> <i>Note: the following operations will overwrite any data stored on the SD card.</i>

First, find the disk name of the SD card on your PC:

1. run the <b>fdisk</b> command. Observe the disk names displayed, e.g. /dev/sda, /dev/sdb, /dev/sdc etc.: <br>
<code>sudo fdisk -l</code>

2. insert the SD card in your PC flash reader/writer, and run the <b>fdisk</b> command again. The SD
card will now appear with a disk name, e.g. /dev/sdd

3. Unmount the SD card if needed (it may have been auto-mounted). Example:<br>
<code>umount /dev/sdd1 /dev/sdd2</code>

Now write the Raspbian image to the SD card:

<code>sudo dd bs=4M if=2017-02-16-raspbian-jessie-lite.img of=/dev/sdd</code>

If the write fails, try using a 1M block size. This will take significantly longer:

<code>sudo dd bs=1M if=2017-02-16-raspbian-jessie-lite.img of=/dev/sdd</code>

This operation will take several minutes to complete.

<h2>Perform initial setup</h2>

Now that the SD card has been prepared, we'll boot up the Pi and perform the initial OS configuration:

1. connect the HDMI cable, Ethernet cable, and USB keyboard + mouse to the Pi.

2. insert the SD card into the slot on the Pi.

3. connect the 5v power supply.

*Note: the HDMI cable must be connected before booting the Pi, otherwise the display will remain
blank until the next reboot.

To start the Raspbian configuration utility, open a terminal window and run the command:

<code>sudo raspi-config</code>

Perform the following actions:
+ Chanage user password
+ Hostname
+ Boot options &#x279e; B1 Desktop / CLI &#x279e; B1 Console (text console, requiring user to log in)
+ Interfacing options &#x279e; P2 SSH &#x279e; Enable SSH
+ Advanced Options
	+ A1 - Expand filesystem
	+ A3 - Memory split (leave at the default 64)
+ Localisation options
	+ I2 - Change timezone


Select <b>Finish &#x279e; Yes</b> to complete the initial configuration and reboot the Pi.

<h2>Configure network</h2>

<img src="https://cloud.githubusercontent.com/assets/10369989/6789777/2b9926d4-d160-11e4-839f-c8ad7c389475.png" alt="warning" width="30"> <i>Note: if you are installing the VPN Client Gateway on Raspbian Stretch (Debian 9), please pay attention to the following information.</i>

Raspbian Stretch (Debian 9) introduces a significant change to the way we work with network interfaces: <b>Predictable Network Interface Names</b>. Network interface names now include the MAC address of the interface which means that instead of 'eth0' your network interface is now named 'enxb827eb123456' or similar.

This change is a good one for several reasons, but it does cause issues with the VPN Client Gateway setup in that the various related scripts expect the ethernet interface name to be 'eth0'. The long term solution is to update the scripts to accomodate the new naming scheme, but for the interim we'll use a workaround: renaming the ethernet interface to 'eth0' via a udev rule.

First, find the MAC address for the ethernet interface:

<code>ip addr show</code>

Look for the link/ether MAC address (in this example, it is b8:27:eb:53:0c:4e):

```
2: enxb827eb530c4e: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether b8:27:eb:53:0c:4e brd ff:ff:ff:ff:ff:ff
    inet 10.1.2.3/24 brd 10.1.2.255 scope global enxb827eb530c4e
       valid_lft forever preferred_lft forever</code>
```
Now create a udev rule file:

<code>sudo nano /etc/udev/rules.d/70-persistent-net.rules</code>

add the following rule, using your MAC address (not the one shown):

<code>SUBSYSTEM=="net", ACTION=="add", DRIVERS=="?\*", ATTR{address}=="<b>b8:27:eb:53:0c:4e</b>", ATTR{dev_id}=="0x0", ATTR{type}=="1", KERNEL=="eth*", NAME="eth0"</code>

Now save the file and reboot:

<code>sudo reboot</code>

At the login prompt, log in using the username ‘pi’ and the password you entered in the setup utility. Use the <b>ifconfig</b> command to view the Pi's IP address:

<code>ifconfig eth0</code>

You can now log in to your Pi via ssh from your desktop PC, e.g.:

<code>ssh -l pi 10.1.2.50</code>

<h3>Assign a static IP address</h3>
Edit the file /etc/dhcpcd.conf:

<code>sudo nano /etc/dhcpcd.conf</code>

Here is an example /etc/dhcpcd.conf with static IP:
```
interface eth0
static ip_address=10.1.2.50/24	
static routers=10.1.2.1
static domain_name_servers=8.8.8.8 8.8.4.4
```

<i>*Note: modify the settings to match your network.</i>

Reboot the Pi:

<code>sudo reboot</code>

After the Pi has rebooted, verify that the static IP address is being used.

<img src="https://cloud.githubusercontent.com/assets/10369989/6789777/2b9926d4-d160-11e4-839f-c8ad7c389475.png" alt="warning" width="30"> <i>Note: remember to reserve the Pi's IP address in your home network router to prevent conflicts.</i>

<h2>Update Raspbian</h2>
Run the following commands to update the Raspbian OS and supporting software to the latest release:

<code>sudo apt-get update</code>

<code>sudo apt-get upgrade</code>

The upgrade operation will take several minutes to complete

<hr>

[Proceed to Part 2: Install and configure supporting services](https://github.com/mr-canoehead/vpn_client_gateway/wiki/Installation-Guide---Part-2:-Install-and-configure-supporting-services)