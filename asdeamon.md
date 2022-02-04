## bb_mqtt as Deamon

If you want to send the BlueBattery Data to another server via MQTT it's helpful to start the bb_mqtt as a deamon.

Here a example with Systemctl based on Debian Linux systems like Bullseye for the Raspberry Pi.

At first we need a file in /lib/systemd/system/

`sudo nano /lib/ststemd/system/bluebattery.service`

This file we fill with the follow code and save this file `ctrl`&`x`

``[Unit]
Description=Bluebattery Service
After=multi-user.target
 
[Service]
ExecStart=/usr/bin/python3 /usr/local/bin/bb_mqtt aa:bb:cc:dd:ee:ff #Mac des BB ist optional! 
 
[Install]
WantedBy=multi-user.target``


