<img src="https://cloud.githubusercontent.com/assets/10369989/6789777/2b9926d4-d160-11e4-839f-c8ad7c389475.png" alt="warning" width="30"> <i>Contributors: please read the [Code Freeze Notice](https://github.com/mr-canoehead/vpn_client_gateway/wiki/Code-Freeze-Notice)!</i>

<h2>Prepare the SD card</h2>
The Raspberry Pi expects a boot loader and operating system on the SD card. In order to use the Pi, you must first install the operating system. For this implementation we’ll use Raspbian (a Debian build optimized for the Pi hardware). Download the Raspbian Stretch Lite (2018-10-09) image; links are provided at the following website:

[http://www.raspberrypi.org/downloads](http://www.raspberrypi.org/downloads)

<img src="https://cloud.githubusercontent.com/assets/10369989/6789777/2b9926d4-d160-11e4-839f-c8ad7c389475.png" alt="warning" width="30"> <i>Note: each new release of Raspbian introduces changes which may cause problems with the VPN Client Gateway installation procedure and could possibly break one or more scripts. This install guide has been updated and tested to work with the recent Raspbian Stretch Lite(2018-10-09) release.</i>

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

<code>sudo dd bs=4M if=2018-10-09-raspbian-jessie-lite.img of=/dev/sdd status=progress</code>

If the write fails, try using a 1M block size. This will take significantly longer:

<code>sudo dd bs=1M if=2018-10-09-raspbian-jessie-lite.img of=/dev/sdd status=progress</code>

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
+ Change User Password
+ Network Options &#x279e; N1 Hostname
+ Boot options &#x279e; B1 Desktop / CLI &#x279e; B1 Console (text console, requiring user to log in)
+ Localisation options &#x279e; I2 Change timezone
+ Interfacing options &#x279e; P2 SSH &#x279e; Enable SSH
+ Advanced Options
	+ A1 - Expand filesystem
	+ A3 - Memory split: set to 16 MB


Select <b>Finish &#x279e; Yes</b> to complete the initial configuration and reboot the Pi.

<h2>Configure network</h2>

At the login prompt, log in using the username ‘pi’ and the password you entered in the setup utility. Use the <b>ip</b> command to view the Pi's IP address:

<code>ip addr</code>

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
static domain_name_servers=209.222.18.222 209.222.18.218
```

<i>*Note: modify the settings to match your network. You should use your VPN provider's DNS servers for the domain_name_servers setting.</i>

Reboot the Pi:

<code>sudo reboot</code>

After the Pi has rebooted, verify that the static IP address is being used.

<img src="https://cloud.githubusercontent.com/assets/10369989/6789777/2b9926d4-d160-11e4-839f-c8ad7c389475.png" alt="warning" width="30"> <i>Note: remember to reserve the Pi's IP address in your home network router to prevent conflicts.</i>

<h2>Update Raspbian</h2>
Run the following commands to update the Raspbian OS and supporting software to the latest release:

<code>sudo apt update</code>

<code>sudo apt upgrade -y</code>

The upgrade operation may take several minutes to complete

<hr>

[Proceed to Part 2: Install and configure supporting services](https://github.com/mr-canoehead/vpn_client_gateway/wiki/Installation-Guide---Part-2:-Install-and-configure-supporting-services)