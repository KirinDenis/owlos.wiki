### How to build

if your board based on ESP8266, please use -> [ESP8266 prepared assembly](https://github.com/KirinDenis/owlos/tree/ESP8266_Build)

1. install [PlatformIO IDE](https://platformio.org/)

2. install COM port drivers for your board

3. in PlatformIO open OWLOS workspace 

4. setup your build configuration in [config.h](https://github.com/KirinDenis/owlos/blob/master/OWLOS/src/src/config.h) file

   4.1. Select WiFi Mode [Access Point, Station or both Access Point and Station](https://github.com/KirinDenis/owlos/wiki/%D0%9Eperating-modes-RU)
   DEFAULT_WIFI_ACCESS_POINT_AVAILABLE 1 Access Point mode is on
   DEFAULT_WIFI_STATION_AVAILABLE 1 Station mode is on - setup your DEFAULT_WIFI_STATION_SSID and DEFAULT_WIFI_STATION_PASSWORD

   4.2  Enable USE_HTTPS_SERVER for on build-in HTTPS RESTful API server ([see: how to generate certificates](https://github.com/KirinDenis/owlos/blob/master/OWLOS/openssl/opensslcommand.txt) 

   4.3  Enable USE_HTTP_SERVER for on build-in HTTP RESTful API server     

   4.4  Enable USE_HTTP_CLIENT for on build-in HTTP RESTful API client (sends PUSH to target server)

   4.5  Enable USE_UPDATE_SERVICE for on update OWLOS firmware over GitHub      

   4.6  Enable USE_OTA_SERVICE for on upload OWLOS firmware "Over The Air" with use PlatformIO

   4.7  Enable USE_MQTT for on MQTT client

   4.7.1 At OWLOS/drivers/NetworkDriver.cpp use DEFAULT_MQTT_nnn to setup MQTT client connection parameters

   4.8  Enable USE_UART for on build-in AT+ UART command interface

   4.9  Enable USE_DRIVERS for on build-in actuators and sensors driver manager

   4.9.1 Enable drivers what you need to use (USE_nnn_DRIVER defines)    

5. build and upload OWLOS firmware to your board

