# Flashing Firmware Update

The glitchy has two parts to it's software. The board firmware and the web page GUI on the SD card. 

## Web GUI on SD Card
Updating the code on the SD card is very easy. Pull the SD card from the glitchy, bring it up in your computers file browser. Delete the old files and copy the new files. You can get the SD card files from the [releases](https://github.com/miswired/glitchy/releases), or go to the [web GUI repo](https://github.com/pkopysci/miswired-glitchy-vue-app) directly to compile or copy the files. 

## Board Firmware
There are two paths to programming and flashing the board firmware.

Option 1: Setup the Arduino environment, compile and flash using the Arduino software.  
- Instructions can be found on the wiki [here](https://github.com/miswired/glitchy/wiki/Guide-%E2%80%90-Arduino-Setup).

Option 2: Flash using esptool  
- Grab the latest from the [releases](https://github.com/miswired/glitchy/releases) folder.
- Make sure you have esptool installed (comes as part of the esp32 board support module from Arduino). Also make sure you have the correct version of the ESP32 board support. See the Arduino setup guide [here](https://github.com/miswired/glitchy/wiki/Guide-%E2%80%90-Arduino-Setup) for instructions. 
- Make sure you have Python installed
- Extract the binaries from the release zip and navigate to the folder in a command terminal
- Update the following command to match the directories on your system to program.
```
python3 ~/.arduino15/packages/esp32/tools/esptool_py/4.5.1/esptool.py --chip esp32s3 --port /dev/ttyUSB0 --baud 921600 --before default_reset --after hard_reset write_flash -z --flash_mode dio --flash_freq 80m --flash_size 8MB 0x0 ./Glitchy.ino.bootloader.bin 0x8000 ./Glitchy.ino.partitions.bin 0xe000 ~/.arduino15/packages/esp32/hardware/esp32/2.0.17/tools/partitions/boot_app0.bin 0x10000 ./Glitchy.ino.bin
```

## Tips
Setting up the programming environment is highly recommended as it allows you to change the code and modify the system. It's also the easiest way to program it as you have to install almost everything anyway if you choose to use the esptool to program anyway.  
  
Make sure you are using matching SD card versions and firmware. Do not just update one! The best way to do this is grab the latest release. We will try our best to keep the latest main branches in both the web gui and board repos compatible, but it's not guaranteed.  

