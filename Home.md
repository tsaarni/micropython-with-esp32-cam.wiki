
# MicroPython on ESP32 with OV2640 camera module support

![Imgur](https://i.imgur.com/1eOJrXK.jpg)


* Module is available from various places (see [here](https://www.banggood.com/Geekcreit-ESP32-CAM-WiFi-+-Bluetooth-Camera-Module-Development-Board-ESP32-With-Camera-Module-OV2640--p-1394679.html) for one reseller)


## How to compile 

Create work directory

    mkdir micropython
    cd micropython
    export MICROPYTHON=$PWD

Install python dependencies

    virtualenv -p python3 venv
    . venv/bin/activate
    pip install pyserial pyparsing

Setup ESP-IDF according to instructions for [MicroPython port to the ESP32](https://github.com/tsaarni/micropython-with-esp32-cam/blob/esp32-camera-for-micropython/ports/esp32/README.md)
 
     cd $MICROPYTHON
     git clone https://github.com/espressif/esp-idf.git
     git checkout <Current supported ESP-IDF commit hash>   # run `make` to find out hash for ESP-IDF
     git submodule update --init --recursive

Setup toolchain for ESP-IDF according to https://docs.espressif.com/projects/esp-idf/en/latest/get-started/linux-setup.html.  Uncompress it in `$MICROPYTHON` and add to path

    export PATH=$PATH:~/packages/micropython/xtensa-esp32-elf/bin

Clone the [esp32-camera-for-micropython](https://github.com/tsaarni/esp32-camera-for-micropython) repository under esp-idf components

    cd $MICROPYTHON/esp-idf/components
    git clone https://github.com/tsaarni/esp32-camera-for-micropython.git
    export ESPIDF=~/packages/micropython/esp-idf

Clone [micropython-with-esp32-cam](https://github.com/tsaarni/micropython-with-esp32-cam)

    cd $MICROPYTHON
    git clone https://github.com/tsaarni/micropython-with-esp32-cam.git
   
Compile

    cd $MICROPYTHON/micropython/ports/esp32
    make V=1 SDKCONFIG=boards/sdkconfig.esp32cam -j 


## How to flash

The module does not expose chip enable pin ('EN' pin 3), therefore the reset button needs to be manually pushed in order to switch between normal and programming mode (see [here](https://github.com/espressif/esptool/wiki/ESP32-Boot-Mode-Selection) for instructions how to enter to bootloader automatically).

USB UART is configured in 3.3V mode.

5V pin in ESP32-CAM module is connected to 5V external power supply. 

| USB UART   | ESP32-CAM  |
|------------|------------|
| TX         | U0R        | 
| RX         | U0T        |
| DTR        | IO0        |
| CTS        |            |
| GND        | GND        |
| VCC        |            |


Enter programming mode 

    miniterm.py /dev/ttyUSB0 115200 --dtr 1   # programming mode 
    # press reset button on the module to enter programming mode

For flashing run following command

    cd $MICROPYTHON/micropython/ports/esp32
    make deploy

Then boot to normal mode

    miniterm.py /dev/ttyUSB0 115200 --dtr 0   # normal mode 
    # press reset button on the module to enter normal mode

While running miniterm, you can press CTRL-T + CTRL-D to switch between DTR 0 and 1.


