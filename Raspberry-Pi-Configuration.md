## What you need

* Raspberry Pi (B/2/3)
* SD Card
* SD Card Writer
* HDMI Display Device
* USB Keyboard

## Rasbian Install

Download latest Raspbian Distro: <https://www.raspberrypi.org/downloads/raspbian/>

I used the JESSIE LITE version

Refer to Raspberry Pi's installation guide.

## Start your Raspberry Pi and Log in

Connect your raspberry pi to a HDMI enabled monitor or tv. 
Connect the USB keyboard to your pi.
Insert your flashed SD card with Raspbian.
Power on the Raspberry Pi

The Raspberry Pi should boot up and prompt you for a login.

The default login is:

    username: pi
    password: raspberry

## Update Aptitude to the latest packages.

Update the aptitude sources with the command below:

`sudo apt-get update`

## Expand the file system

To have space for new programs, you will want to expand the file system.

Enter the raspberry pi configuration by using the following command:

`sudo raspi-config`

Here you have a quick and easy way to expand the filesystem.

## Set the device name (hostname)

You will want to set a unique hostname to make the device discoverable on your network.

### Through interface

Enter the raspberry pi configuration by using the following command:

`sudo raspi-config`

### Manual

Set the device hostname by editing `/etc/hostname`

    sudo nano /etc/hostname

This should be a single line with the device name. Spaces are not allowed. You will not want to use `.` because anything after the period gets treated as a domain tld.

    my-dcc-master

You will save by pressing `CTRL` or `COMMAND` and `S` at the same time.

Hit `ENTER` to confirm your save.

You will then need to edit your `/etc/hosts` file to update the local ip mapping to your new hostname.

    sudo nano /etc/hosts

Add a new line of

    127.0.0.1 my-dcc-master

Save this file as well.

## ~.local Access

By default your raspberry pi is accessible through mDNS while it is attached to your network. If your device name was `my-dcc-mastermaster` you would be able to access the device via SSH or other methods with the address of `my-dcc-master.local`.

**NOTE: ** On windows you may need to install bonjour to use mDNS. Easiest way is to install Bonjour Print Services from Apple. <https://support.apple.com/kb/DL999?viewlocale=en_US&locale=en_US>

## Install Mosquitto

Install Mosquitto with the following command:

`sudo apt-get install mosquitto`

## Install Node.js and NPM

    sudo apt-get install nodejs npm

## Install Node.js MQTT library

Use npm to install the node.js mqtt library and then create a symbolic link to run nodejs as node (an oddity of Debian) from the command line.

    sudo npm install mqtt -g
    sudo ln -s /usr/bin/nodejs /usr/bin/node

## Install Node-RED

Install Node-RED to setup flows for your MQTT Pi.

    sudo apt-get install nodered

### Autostart

Enable node-red to auto start on pi.

    sudo systemctl enable nodered.service

### Configure

Edit the `settings.js` file for node-red

    cd
    sudo nano .node-red/settings.js

Change the following line:

    // By default, the Node-RED UI is available at http://localhost:1880/
    // The following property can be used to specifiy a different root path.
    // If set to false, this is disabled.
    // httpAdminRoot: '/red',

To:

    // By default, the Node-RED UI is available at http://localhost:1880/
    // The following property can be used to specifiy a different root path.
    // If set to false, this is disabled.
    httpAdminRoot: '/admin',

And 

    // By default, all user data is stored in the Node-RED install directory. To
    // use a different location, the following property can be used
    //userDir: '/home/no1/.node-red/',

To

    // By default, all user data is stored in the Node-RED install directory. To
    // use a different location, the following property can be used
    userDir: '/home/pi/.node-red/node_modules',

## Intall Git Client

    sudo apt-get install git

## Install CouchDB

    sudo apt-get install couchdb

Go to http://[hostname]:5893/_utils and set an admin password

Create a database of "engines"

Edit `/etc/couchdb/local.ini` by adding a line to the `[httpd]` aread

    enable_cors = true

Create a config section for `[cors]` to enable connections from all sources.

    [cors]
    origins = *

## Install NodeRED Couchdb Nodes

    npm install node-red-contrib-couchdb