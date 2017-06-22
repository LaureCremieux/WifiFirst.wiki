# WifiFirst wiki

## How to use it

1. Put the WifiFirst package in the location of your choice (later called "location"")

2. Run : sh CreateInterfaces.sh, to initialise interfaces files

3. Create cron as root :
* Run : sudo crontab -e 
* In the file, copy : */5 * * * * /"location"/WifiFirst/setNetwork.sh (chose the frequency that you want)
* Save and exit

## How it works

The WifiFirst program is meant to be used as a cron, which prioritises the wifi route over the 3G dongle usb route when your computer is connected to both. 

### Overview

The cron runs the main script **setNetwork.sh** at a frequency defined by you.

**setNetwork.sh** looks at the routing table of the computer to see which networks it is connected to.
We most likely will see wifi and ethernet routes, followed by their "metric". The lower the route metric, the more prioritised the route is. By default, the ethernet metric is 100, and the wifi metric varies.

If the prioritised route is the 3G dongle usb, the program tests the speed of the wifi. 
* If the response time of the wifi to a google request is higher than 1 second, the metrics don't change and the 3G dongle usb remains prioritised over wifi
* Otherwise the program changes the wifi metric to prioritise it over 3G dongle usb, by calling the script **WifiFirst.sh** (see below to understand how it works)

If the prioritised network is the wifi, the program tests the speed of the wifi. 
* If the response time of the wifi to a google request is lower than 1 second, the metrics don't change and the wifi remains prioritised over 3G dongle usb 
* Otherwise the program changes the wifi metric to deprioritise it vs 3G dongle usb, by calling the script **3gFirst.sh** (see below to understand how it works)

### How to change the metrics

The scripts **3gFirst.sh** and **WifiFirst.sh** aim at changing the wifi metric to make it lower or higher than the 3G dongle usb metric. For example, let us look at 3gFirst that deprioritize the wifi vs 3G dongle usb:

* It adds the following lines to the file /etc/network/interfaces:
```
auto wlp1s0
iface wlp1s0 inet dhcp
metric 600
```
600 (metric that we want to set for wifi) > 100 (default metric of 3G dongle usb), so 3G dongle usb will be prioritized

* It restarts the networking service to apply the changes

* Once the changes have been applied, it clears the file /etc/network/interfaces
