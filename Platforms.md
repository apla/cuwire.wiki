---

layout: wiki-gui-page
permalink: /cli/Platforms/

---

#Platforms

This project based on [Arduino IDE 3rd party hardware specification](https://github.com/arduino/Arduino/wiki/Arduino-IDE-1.5---3rd-party-Hardware-specification). Most of alternatives is actually have hardcoded commands to compile and upload.

In future project will support any build system.

## Easy migration plan

For now, cuwire requires at least Arduino IDE 1.5+. In near future, cuwire will not depend on the IDE, but platform toolchain only. For beginners and switchers in case when we locate local installation of Arduino, Energia, Maple, Galileo and so on, we allow user to use that toolchain if toolchain major version is supported by cuwire.

## Tested platforms

Compilation, upload and serial monitor is tested without issues on:

 * Atmel AVR: Arduino Uno, Arduino Mega 2560, Arduino Pro mini clone with USB-UART adapter;
 * Atmel ARM: Arduino Due;
 * Nordic ARM: Rfduino ([more info…](PlatformsRFduino));
 * TI Tiva: Stellaris launchpad ([more info…](PlatformsStellaris));
 * TI msp430: MSP-EXP430G2 launchpad ([more info…](PlatformsMSP430));
 * Intel x86: Galileo (compile only at this time, need to [solder serial cable](https://www.google.com/search?num=50&rls=en&q=weird+intel+galileo+3.5+jack), [diy cable community guide](https://communities.intel.com/message/208514#208514))([more info…](PlatformsIntel));
 * STM32: chinese maple mini clone (STM32F1), compile only ([more info…](PlatformsSTM32)).

## New platforms

### DigiSpark [almost ready](https://github.com/digistump/DigistumpArduino)

1. change runtime.ide.path to runtime.hardware.path
2. add tools

### Stellaris launchpad [platform.txt](https://gist.github.com/apla/5f2bfdee93ed75139620)

1. add `platform.txt`
1. add `<board-name>.build.board=<board.name>` for every board within `boards.txt`

compiles just fine, upload requires some work

### MSP430 arduino integration - try [this](https://gist.github.com/apla/48d6613e614f57cbdec8) or [this](https://github.com/panStamp/panstamp/tree/master/arduino-1.5/arduino-1.5_patch/hardware/panstamp/msp430):

 * http://www.panstamp.com
 * http://forum.arduino.cc/index.php?topic=267356.0
 * https://github.com/panStamp/panstamp/wiki/First%20steps

### nRF51822

https://github.com/RedBearLab/nRF51822-Arduino

### MBED micro

https://github.com/mbedmicro/mbed

### ATtiny

https://code.google.com/p/arduino-tiny/

### spark.io

https://github.com/spark/spark-cli

### STM32

 * http://www.rogerclark.net/stm32f103-and-maple-maple-mini-with-arduino-1-5-x-ide/
 * https://github.com/MakerLabMe/STM32_Arduino_Cores
 * https://github.com/Ell-i/Runtime/tree/master/stm32/variants
 * additional resources on [olimex](https://www.olimex.com/Products/Duino/STM32/OLIMEXINO-STM32/)

### ESP8266

 * http://www.esp8266.com/viewtopic.php?f=12&t=806
 * https://github.com/Karang/Ardunet (http://www.esp8266.com/viewtopic.php?f=8&t=241&start=30)
 * https://github.com/thesamprice/esp8266_arduino

ESP8266 power consumption http://www.esp8266.com/viewtopic.php?f=8&t=716

### teensy

http://www.pjrc.com/teensy/teensyduino.html

### PIC32

https://github.com/chipKIT32/chipKIT32-MAX
http://chipkit.net/started/install-chipkit-software/installing-mpide-mac-os/

### more

makefiles: https://github.com/TimReset/arduino-cmake
additional platforms from: http://embedxcode.weebly.com

https://github.com/mikaelpatel/Cosa