To find available wifi networks:
`sudo iwlist wlan0 scan`

## Single network config
To configure ONE network (from [here](http://coffeetime.solutions/configure-wifi-connection-raspbian-stretch-lite-raspberry-pi/)):  
`sudo su`  
`wpa_passphrase [YOUR_SSID] [YOUR_PASSWORD] >> /etc/wpa_supplicant/wpa_supplicant.conf`  

Then, edit that file and remove the cleartext psk.  Then do:  
`wpa_cli reconfigure`

## Multiple network config
GLENN NOTES...NOT VALID YET!!!
In wpa_supplicant.conf, add an ID string to each network...like this:
network = {  
<sp><sp>ssid="your_network"  
<sp><sp>psk=encoded_data  
<sp><sp>id_str="home"  
}  