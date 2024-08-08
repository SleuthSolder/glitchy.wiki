# Setting up and connecting to Glitchy
This is a quick setup guide to get you connected to the Glitchy
![20240807_204203](https://github.com/user-attachments/assets/d347b32b-8900-4c41-9754-32de856365a8)

- Place the SD card in the SD card holder
- Power the Glitchy though the micro-USB cable
- By default the board will host it's own wifi server with an SSID of "ESP32-Access-Point" and a password of "123456789" (without quotes).
- Open a browser and browse to the default IP of 192.168.4.1


## Changing the network settings
- There are two options for connecting to the Glitchy over WiFi. You can have it host it's own AP (default) or you can tell it to connect to an existing network. 
- While there isn't an inherent security risk letting others connect to the board with the default SSID and password. You might want to change it. You can do this by editing the sketch for the board. See the guide to building the Arduino environment here [Arduino-Setup](https://github.com/miswired/glitchy/wiki/Guide-%E2%80%90-Arduino-Setup)
![AP Setup](https://github.com/user-attachments/assets/be934719-579e-41cd-9e21-a21b2e09c92f)
- To switch to connecting to an existing network, edit the file named "Rename Me To wifi_credentials.h" and place your SSID and password in there. Then rename to file to wifi_credentials.h. 
- Next you need to tell the chip to boot in client mode by commenting out this define.
![image](https://github.com/user-attachments/assets/90fbd432-fb98-4c40-9f3e-6ac794f430e8)
- We are currently working on making all these settings accessible from a configuration file on the SD card so no coding and programming will be needed. 


