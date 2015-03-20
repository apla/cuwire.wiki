---

layout: wiki-cli-page
permalink: /cli/PlatformsAtmel/

---

![atmel](atmel.svg)

## Platform: Atmel

### ATmega Boards

Most of Arduino ATmega boards are supported if you just have Arduino IDE installed.

#### Teensy 2.x

Teensy 2.x are supported via Teensyduino — Patch for Arduino IDE.
You can follow [instruction on PJRC site](https://www.pjrc.com/teensy/teensyduino.html) to add Teensy support.

### ATtiny boards — not tested yet

ATtiny boards is supported by third party hardware spec.

You can use [guide](http://highlowtech.org/?p=1695) to add ATtiny platform.

ATtiny projects links:

 * https://github.com/damellis/attiny
 * http://sourceforge.net/projects/ard-core13/
 * https://code.google.com/p/arduino-tiny/
 * https://github.com/TCWORLD/ATTinyCore

### DigiSpark by DigiStump — not tested yet, board on way

DigiSpark is very small ATtiny board. DigiStump team released it's own Arduino IDE clone for
DigiSpark boards.

https://github.com/digistump/DigistumpArduino

1. change `runtime.ide.path` to `runtime.hardware.path`
2. add tools

### SAM (ARM architecture boards)

Arduino Due is tested, works fine.
