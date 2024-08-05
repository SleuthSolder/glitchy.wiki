# Arduino Setup

- Install Arduino V1 IDE, not V2
  - Make sure to follow the Arduino setup instructions and if you are on Linux, add yourself the the appropriate group (usually dialout) to get access to write to the board. Also remove or disable modem manager if applicable to your install.
- Install board support for the ESP32. 
  - Tools > Boards > Boards Manager
  - USE VERSION 2.0.17 by Espressif (3.0 has issues)  
![image](https://github.com/user-attachments/assets/c2b6607a-ff81-4f74-957b-ebccd909fada)
- Install Arduino Libraries
  - Sketch > Library Manger
  - ESPAsyncWebSrv by dvarrel. I used version 1.2.7 as of this writing
  - When it asks install all dependencies  
![image](https://github.com/user-attachments/assets/bd3594e1-480d-4e69-8b63-38637e439069)
  - Aruinojson by Benoit Blanchon. I used version 7.1.0 as of this writing
![image](https://github.com/user-attachments/assets/3b4b3899-1e4d-4d03-8718-55282237a670)
  - Install the three zipped up libraries from this repo under code>libraries



