# Objective: Build a Alexa enabled function for the XGIMI Projectors

## Hardware required:
    1. ESP32S3 - like https://www.amazon.com/Hosyond-Development-Dual-Mode-Compatible-ESP32-S3-WROOM-1/dp/B0F5QCK6X5/

## Software required:
    1. None - if do not need to compile use the flash procedure
    2. Compile and change: 
        1. VS code 
        2. pioarduino

## Online accounts REQUIRED
    1. Amazon Alexa - https://alexa.amazon.com/
    2. Arduino Iot Cloud -  https://app.arduino.cc/devices



## Features
    1. Controls XGIMI Projectors 
        1. XGIMI Horizon Ultra"  
        2. XGIMI  Elfin
        3. XGIMI Z6X
        4. XGIMI Horizon Pro 4K
        5. XGIMI H3
        6.XGIMI H3S-a
        7. XGIMI H3S-b
        8. XGIMI H5
        9. XGIMI H1S
        10. XGIMI Z4Air
        11. XGIMI Horizon
    2. Able to power on the projector as if you hit the "on" button on the remote 
    3. Able to "power down" the projector 
    4. Able to run an additional servo for other manual options
    5. Able to run a 5v relay for other add on automation with
    6. Voice commands via alexa or goolge
    7. OTA update avaliable 
    8. Web status 
    9. Web remote GUI 


## How to Install from v2.0 
1. Download the ESP32 Flash tool from:
     https://github.com/synapse-2/XGIMI_ALEXA_INTEGRATION/blob/main/Archive/ESP32%20flash%20tool/flash_download_tool.zip
2. Download the latest full flash release from (these are the files with .bin extension):
    https://github.com/synapse-2/XGIMI_ALEXA_INTEGRATION/releases/latest
3. Run flash_download_tool_3.9.9_R2.exe
4. Select the following:
    1. Chip Type: ESP32-S3
    2. WorkMode: develop
    3. LoadMode: USB

        ![alt text](flash_tool_image1.jpg)
5. Select OK
6. Go to the chipinfo tab 
7. Select the right COM port 
8. Hit "Chip Info" 
9. Shoud get the following info, if not use another COM port
![Get the chip info](flash_tool_image2.jpg)
10. Select SPIDownload
    1. Select the right COM port for the chip
    2. Set Flash/SPI Mode:DIO
    3. Set Flash/SPI Freq:40
    4. uncheck "do not change bin" 
    5. Slect highest baud avaliable
    6. Hit "Erase" button 
    7. The staus will go from "SYNC"- > "Download" - > "Finish"
    Sync
    ![SYNC](flash_tool_image3.jpg)
    Download
    ![Download](flash_tool_image4.jpg)
    Finish
    ![Finish](flash_tool_image5.jpg)
    8. If stuck on "SYNC" in the dos window try htting the "REST" button on the ESP32
    9. If still stuck You may need to power up the ESP32 chip by holding the boot button while inserting the usb cable to get to "BOOTLOADER" mode

11. Now fill in the firmware files
12. Use the following to file names and address location 
    1. file name: bootloader.bin @ 0x0
    2. filename: partitions.bin @ 0x8000 
    3. filename firmware.bin @ 0x20000 
    4. filename fatfs.bin 0x731000
13. Make sure all 4 check boxes next to file names are checked and the names Green
14. Then hit "START" button 
    ![Start](flash_tool_image11.jpg)
    15. The staus will go from "SYNC"- > "Download" - > "Verifying" -> "Finish"
    Sync
    ![Sync](flash_tool_image11.jpg)
    Download
    ![Download](flash_tool_image12.jpg)
    Verifying
    ![Verifying](flash_tool_image13.jpg)
    Finish
    ![Finish](flash_tool_image14.jpg)
    1. Dos screen out for the esp32 flasher will wait for the sync by displaying "......" 
    1. If stuck on "SYNC" try htting the "REST" button on the ESP32
    2. If still stuck You may need to power up the ESP32 chip by holding the boot button while inserting the usb cable to get to "BOOTLOADER" mode
15. The dos window of the esp32 falstool will show this output 
![Finish](flash_tool_image14.jpg)
16. All done Now you should be able to rest the chip and it will be in AP mode i.e. you will need to conncet to do WiFi config under the usage steps

# SETUP
    01. Must set up the AIOT account/device and thing 
    02. Create an Arduino Cloud account at: https://app.arduino.cc/
    03. Create a device (name does not matter) in arduino cloud using the "+device button at : https://app.arduino.cc/devices
        01.  Select "compatible device" option
        02.  Select "ESP32" option
        03.  Select "Arduino Nano ESP32" from the drop down
        04.  Hit continue
        05.  Give a name
        06.  NOTE the DEVICE ID and SECRET KEY. This needs to  be loaded in the settings. 
        07.  SECRET KEY is only displayed once so you will have to re do this step if you forget it

    04. Create a thing (name does not matter) in the arduino cloud using the "+thing" button at : https://app.arduino.cc/things 
    05. Add a variable to the thing called "projector" (name does matter) if you want it something different change it in the thingProperties.h and related references in main.cpp 
    06. The "projector" variable should be of 
        a. type "Television"
        b. variable permission : read & write
        c. Variable update policy: On change

    07. Associate the thing with the device you created in step 3 (on the things page)
    08. Select the smart home integration as Alexa (on the things page)
    09. Go to Alexa app on the phone etc and add the alexa skill for arduino and the device you want refer to this guide: https://docs.arduino.cc/arduino-cloud/guides/alexa/

# USAGE

01. Red solid light means we are in AP mode and cannot connect to WiFi - need to configure the WiFi ssid and pass key by joining the ESP_XXXX WiFi network

    ![ESP_XXXX WiFi](Usage_AP_image1.jpg)
02. Connet to the next work and go to open browser: http://xgimi-alexa/

02. Long green blinks mean we have connected to the WiFI network
03. Red blink light means we have not been able to connect to Arduino IoT clout - need to make sure DeviceID and SecretId are set in the settings page
04. Blue blink means we have Bluetooth stack working ok
05. Solid White means we are executing a remote command, be it from alexa or web 
06. Pressing "reset" button will restart the ESP32S3
07. Pressing boot three times within three secs will erase all settings and restart 


# Screen Shots
1. open browser: http://xgimi-alexa/

2. Main screen

    ![alt text](xigimi_remote_screen1.jpg)

3. Login username:admin, password:admin!

    ![alt text](xigimi_remote_screen2.jpg)


4. Settings page

    ![alt text](xigimi_remote_screen3.jpg)

5. Status Page


    ![alt text](xigimi_remote_screen4.jpg)

6. Firmware update page


    ![alt text](xigimi_remote_screen5.jpg)