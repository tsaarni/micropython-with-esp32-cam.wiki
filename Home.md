
# MicroPython on ESP32-CAM with OV2640 camera support

![Imgur](https://i.imgur.com/8v4lsjd.jpg)

This repository contains a fork of [MicroPython](http://micropython.org/) that implements a Python module called `camera` for capturing images with OV2640 camera sensor.

The python module is based on driver by Espressif (see [here](https://github.com/espressif/esp32-camera)).  It utilizes I2S to implement communications with the camera without external FIFO chip.  Very minor change was necessary to make the driver compatible with MicroPython, see fork [here](https://github.com/tsaarni/esp32-camera-for-micropython).  The driver is implemented in C.  Using it requires a custom build of MicroPython itself.  

See the repository [here](https://github.com/tsaarni/esp32-micropython-webcam) for an example on how to use the camera in Python.

The ESP32-CAM module in the picture is available from various places, see [here](https://www.banggood.com/Geekcreit-ESP32-CAM-WiFi-+-Bluetooth-Camera-Module-Development-Board-ESP32-With-Camera-Module-OV2640--p-1394679.html) for one reseller.  I believe these are based on [this](https://www.seeedstudio.com/ESP32-CAM-Development-Board-with-camer-p-3153.html) discontinued product.

The MicroPython logo in the picture above is by [MicroPython project](https://github.com/micropython/micropython/tree/master/logo).

## How to compile 

Create work directory for the code

    mkdir micropython
    cd micropython
    export MICROPYTHON=$PWD

Install Python dependencies

    virtualenv -p python3 venv
    . venv/bin/activate
    pip install pyserial pyparsing

Setup ESP-IDF according to instructions for [MicroPython port to the ESP32](https://github.com/tsaarni/micropython-with-esp32-cam/blob/esp32-camera-for-micropython/ports/esp32/README.md)
 
     cd $MICROPYTHON
     git clone https://github.com/espressif/esp-idf.git
     git checkout <Current supported ESP-IDF commit hash>   # run `make` to find out hash for ESP-IDF
     git submodule update --init --recursive

Setup Espressif toolchain according to instructions [here](https://docs.espressif.com/projects/esp-idf/en/latest/get-started/linux-setup.html).  Uncompress it in `$MICROPYTHON` directory and add compiler to your path

    export PATH=$PATH:~/packages/micropython/xtensa-esp32-elf/bin

Clone the [esp32-camera-for-micropython](https://github.com/tsaarni/esp32-camera-for-micropython) repository under ESP-IDF components sub-directory

    cd $MICROPYTHON/esp-idf/components
    git clone https://github.com/tsaarni/esp32-camera-for-micropython.git
    export ESPIDF=~/packages/micropython/esp-idf

Clone the [micropython-with-esp32-cam](https://github.com/tsaarni/micropython-with-esp32-cam) repository, which is the fork of MicroPython with the camera module implementation

    cd $MICROPYTHON
    git clone https://github.com/tsaarni/micropython-with-esp32-cam.git
   
And finally compile the esp32 port of MicroPython

    cd $MICROPYTHON/micropython/ports/esp32
    make V=1 SDKCONFIG=boards/sdkconfig.esp32cam -j 


## How to flash programs

### Pinout

Configure USB UART in 3.3V mode.

Connect 5V pin of ESP32-CAM module to 5V external power supply. 

Boot mode pin (`IO0') is exposed by the ESP32-CAM module so it can be controlled by the programmer.  However, the module does not expose chip enable pin ('EN' pin 3), therefore the reset button needs to be manually pushed in order to switch between normal and programming mode (see [here](https://github.com/espressif/esptool/wiki/ESP32-Boot-Mode-Selection) for instructions how to enter to bootloader).


| USB UART   | ESP32-CAM  |
|------------|------------|
| TX         | U0R        | 
| RX         | U0T        |
| DTR        | IO0        |
| CTS        |            |
| GND        | GND        |
| VCC        |            |

## Programming

Run following command to flash MicroPython to the chip

    cd $MICROPYTHON/micropython/ports/esp32
    make deploy   # press reset button on the ESP32-CAM to enter programming mode

Then boot to normal mode

    miniterm.py /dev/ttyUSB0 115200 --dtr 0   # normal mode 
    # press reset button on the module to enter normal mode

While running miniterm, you can press CTRL-T + CTRL-D to switch between DTR 0 and 1.


