nanoESP32-C5
-----------
* [nanoESP32-C5 Introduce](#nanoESP32-C5-Introduce) 
* [Chip Diagram](#chip-diagram)
* [Demo](#Demo)
* [Product Link](#Product-Link)
* [Reference](#Reference)

# nanoESP32-C5 Introduce
nanoESP32-C5 is ESP32-C5 dev board made by MuseLab, base on Expressif's ESP32-C5 Modules, with on-board usb-to-serial, TYPE-C, RGB LED, and the dual-USB include usb-to-serial and the USB ESP32-C5 itself, more convenient for development and test.  
![nanoESP32-C5](https://github.com/wuxx/nanoesp32-c5/blob/master/doc/nanoESP32-C5-1.jpg)

# Chip Diagram

![nanoESP32-C5-Chip-Resource](https://github.com/wuxx/nanoesp32-c5/blob/master/doc/ESP32-C5.png)

# Board Info
![nanoESP32-Board-Info](https://github.com/wuxx/nanoesp32-c5/blob/master/doc/nanoESP32-C5-6.jpg)

# Demo
The preset factory test firmware source code is located in the demo directory. and the firmware is in firmware directory, expected that the RGB LED should start to flash after power-on. One of the two TYPE-C interfaces is CH343 USB for debugging and downloading, and the other is the USB of ESP32-C6, how to compile the source code show here
```
$git clone https://github.com/espressif/esp-idf.git
$cd esp-idf && ./install.sh && . ./export.sh
$cd examples/get-started/blink
$idf.py set-target esp32c5
$idf.py -p /dev/ttyACM0 flash monitor

```
# Product Link

[Aliexpress](https://www.aliexpress.us/item/3256805322371819.html?spm=a2g0s.12269583.0.0.41d93b9eV4OIj5&gatewayAdapt=glo2usa&_randl_shipto=US)
[Tindie](https://www.tindie.com/products/johnnywu/nanoesp32-c5-development-board)

# Reference
### esp-idf
https://github.com/espressif/esp-idf
### esp32-c5 get-started
https://docs.espressif.com/projects/esp-idf/en/latest/esp32c5/get-started/
### esp32-c5
https://www.espressif.com/zh-hans/products/socs/esp32-c5
