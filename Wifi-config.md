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
Example, using home and school:
In /etc/wpa_supplicant/wpa_supplicant.conf:

ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev  
update_config=1  
  
network={  
     ssid="SCHOOLS NETWORK NAME"  
     psk="SCHOOLS PASSWORD"  
     id_str="school"  
}  
  
network={  
     ssid="HOME NETWORK NAME"  
     psk="HOME PASSWORD"  
     id_str="home"  
}  