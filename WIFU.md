* iwconfig  : can see if card is connected , see mode and access point
* dmesg | grep 8187 : no errors present , should be working properly
* rmmod r8187 : unload driver
* modprobe rtl8187 : load new driver
* iw list | less : see stuff
* iw dev wlan0 scan | grep SSID  : see all ssid
*  
* iw list wlan0 freqeuncy : see frequency of channel

* iw dev wlan0 scan | egrep "DS\ Parameter\ set|SSID" : see channel and ssid 

* iw dev wlan0 interface add mon0 type monitor : set to monitor mode
* ifconfig mon0 up: set it to on
* iwconfig : check if theres mon0
* tcpdump -i mon0 -s 65000 : check for data packets. which means its working
* iw dev mon0 interface del : delete monitor interface



