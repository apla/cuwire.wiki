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

Compilation only:

 * Intel x86: Galileo (compile only at this time, need to [solder serial cable](https://www.google.com/search?num=50&rls=en&q=weird+intel+galileo+3.5+jack), [diy cable community guide](https://communities.intel.com/message/208514#208514))([more info…](PlatformsIntel));
 * STM32 using [Arduino_STM32](https://github.com/rogerclarkmelbourne/Arduino_STM32): chinese maple mini clone (STM32F1), compile only ([more info…](PlatformsSTM32)).

## New platforms

### DigiSpark [almost ready](https://github.com/digistump/DigistumpArduino)

1. change runtime.ide.path to runtime.hardware.path
2. add tools

### nRF51822

https://github.com/RedBearLab/nRF51822-Arduino

### MBED micro

https://github.com/mbedmicro/mbed

### ATtiny

https://code.google.com/p/arduino-tiny/

### spark.io

https://github.com/spark/spark-cli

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