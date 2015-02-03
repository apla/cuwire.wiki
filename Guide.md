---

layout: wiki-cli-page
permalink: /cli/Guide/

---

# Cli guide

## Installation

Please install using npm

``` sh
npm install -g cuwire
```

## Synopsis

``` sh
cuwire compile -b <board name>
cuwire upload -b <board name> -p <port name>
cuwire ports
cuwire boards
```

See [below](#Usage) for usage examples

## Set Arduino install Location

Arduino default locations for hardware and libraries will be scanned automatically.

* On Mac OS X `/Applications/Arduino.app`

* On Windows `C:\Program Files\Arduino` and `C:\Program Files (x86)\Arduino`

* On Linux `/usr/share/arduino`

* User's `Documents/Arduino` directory

You can add non-standard Arduino IDE location using preferences (see below).

### User preferences

Where does cuwire keep settings data?

cuwire stores settings in a user-specific directory called the user data directory. The name and location of this directory varies depending on the operating system:

 * Windows Vista, Windows 7, Windows 8 or newer `<user home folder>\AppData\Local\cuwire.json`
 * Linux `<user home folder>/.cuwire.json`
 * Mac OS X `<user home folder>/Library/Application Support/cuwire.json`

Supported preferences (for example please take a look to my own [prefs file](https://gist.github.com/apla/6fe7410fd5de58a8ee71)):

 * arduino: non-standard Arduino IDE location
 * sketches: predefined sketches configuration

## Usage

Build error: `no runtimes found #noRuntimesErr`. You'll need to install Arduino IDE.

<div class="terminal"><pre>
<span class="prompt">$</span> <span class="cmd">cuwire build</span>
<span class="cuwire">cuwire</span> <span class="err">no runtimes found #noRuntimesErr</span>
</pre></div>

Board list command.

<div class="terminal"><pre>
<span class="prompt">$</span> <span class="cmd">cuwire boards</span>
<span class="cuwire">cuwire</span> <span class="err">no runtimes found #noRuntimesErr</span>
<span class="cuwire">cuwire</span> boards available:
<span class="yellow">RFduino Boards</span> (RFDuino:arm)
RFduino (<span class="path">RFduino</span>)
<span class="yellow">Arduino AVR Boards</span> (arduino:avr) 1.5.8
LilyPad Arduino USB (<span class="path">LilyPadUSB</span>)
Arduino NG or older (<span class="path">atmegang</span>, models: <span class="yellow">cpu:atmega168</span> [ATmega168], <span class="yellow">cpu:atmega8</span> [ATmega8])
Arduino BT (<span class="path">bt</span>, models: <span class="yellow">cpu:atmega328</span> [ATmega328], <span class="yellow">cpu:atmega168</span> [ATmega168])
Arduino Duemilanove or Diecimila (<span class="path">diecimila</span>, models: <span class="yellow">cpu:atmega328</span> [ATmega328], <span class="yellow">cpu:atmega168</span> [ATmega168])
Arduino Esplora (<span class="path">esplora</span>)
Arduino Ethernet (<span class="path">ethernet</span>)
Arduino Fio (<span class="path">fio</span>)
Arduino Leonardo (<span class="path">leonardo</span>)
LilyPad Arduino (<span class="path">lilypad</span>, models: <span class="yellow">cpu:atmega328</span> [ATmega328], <span class="yellow">cpu:atmega168</span> [ATmega168])
Arduino Mega or Mega 2560 (<span class="path">mega</span>, models: <span class="yellow">cpu:atmega2560</span> [ATmega2560 (Mega 2560)], <span class="yellow">cpu:atmega1280</span> [ATmega1280])
</pre></div>

Port list command.

Usually lists port path/name. Also (if available) USB vendorId:productId,
matching arduino board name, USB device serial, manufacturer name.

<div class="terminal"><pre>
<span class="prompt">$</span> <span class="cmd">cuwire ports</span>
<span class="cuwire">cuwire</span> using runtime from <span class="path">/Applications/devel/Arduino.app/Contents/Java</span>
<span class="cuwire">cuwire</span> serial ports available:
<span class="path">/dev/cu.Bluetooth-Incoming-Port</span>
<span class="path">/dev/cu.Bluetooth-Modem</span>
<span class="path">/dev/cu.wchusbserial14520</span> 0x1a86:0x7523
<span class="path">/dev/cu.usbmodem14541</span> Arduino Uno <span class="path">uno</span> #752323334353519072E1 <span class="yellow">Arduino (www.arduino.cc)</span>
<span class="path">/dev/cu.SLAB_USBtoUART</span> 0x10c4:0xea60  #00897CA6 <span class="yellow">Silicon Labs</span>
<span class="path">/dev/cu.usbserial-DC008W8T</span> 0x0403:0x6015  #DC008W8T <span class="yellow">FTDI</span>
</pre></div>

Compile sketch `samples/ArduinoVoltage/ArduinoVoltage.ino`, targeting `pro mini` board model `16MHzatmega328`.

<div class="terminal"><pre>
<span class="prompt">$</span> <span class="cmd">cuwire build -s samples/ArduinoVoltage/ArduinoVoltage.ino -b pro -m cpu:16MHzatmega328</span>
<span class="cuwire">cuwire</span> using runtime from <span class="path">/Applications/devel/Arduino.app/Contents/Java</span>
<span class="cuwire">cuwire</span> compilation of <span class="path">samples/ArduinoVoltage/</span>
build folder: <span class="path">/var/folders/r4/d4l8c_ts4rsdc670pdkbtr0m0000gp/T/ArduinoVoltage-cuwire-b7034700</span>
<span class="yellow">core</span>	 compile arduino:avr CDC.cpp
<span class="yellow">mkdir</span>	 done 24/24
<span class="yellow">core</span>	 archive arduino:avr CDC.cpp
<span class="yellow">core</span>	 compile arduino:avr HID.cpp
<span class="yellow">core</span>	 archive arduino:avr HID.cpp
<span class="yellow">core</span>	 compile arduino:avr HardwareSerial.cpp
<span class="yellow">core</span>	 archive arduino:avr HardwareSerial.cpp
<span class="yellow">core</span>	 compile arduino:avr HardwareSerial0.cpp
<span class="yellow">core</span>	 archive arduino:avr HardwareSerial0.cpp
<span class="yellow">core</span>	 compile arduino:avr HardwareSerial1.cpp
<span class="yellow">core</span>	 archive arduino:avr HardwareSerial1.cpp
<span class="yellow">core</span>	 compile arduino:avr HardwareSerial2.cpp
<span class="yellow">core</span>	 archive arduino:avr HardwareSerial2.cpp
<span class="yellow">core</span>	 compile arduino:avr HardwareSerial3.cpp
<span class="yellow">core</span>	 archive arduino:avr HardwareSerial3.cpp
<span class="yellow">core</span>	 compile arduino:avr IPAddress.cpp
<span class="yellow">core</span>	 archive arduino:avr IPAddress.cpp
<span class="yellow">core</span>	 compile arduino:avr Print.cpp
<span class="yellow">core</span>	 archive arduino:avr Print.cpp
<span class="yellow">core</span>	 compile arduino:avr Stream.cpp
<span class="yellow">core</span>	 archive arduino:avr Stream.cpp
<span class="yellow">core</span>	 compile arduino:avr Tone.cpp
<span class="yellow">core</span>	 archive arduino:avr Tone.cpp
<span class="yellow">core</span>	 compile arduino:avr USBCore.cpp
<span class="yellow">core</span>	 archive arduino:avr USBCore.cpp
<span class="yellow">core</span>	 compile arduino:avr WInterrupts.c
<span class="yellow">core</span>	 archive arduino:avr WInterrupts.c
<span class="yellow">core</span>	 compile arduino:avr WMath.cpp
<span class="yellow">core</span>	 archive arduino:avr WMath.cpp
<span class="yellow">core</span>	 compile arduino:avr WString.cpp
<span class="yellow">core</span>	 archive arduino:avr WString.cpp
<span class="yellow">core</span>	 compile arduino:avr abi.cpp
<span class="yellow">core</span>	 archive arduino:avr abi.cpp
<span class="yellow">core</span>	 compile arduino:avr hooks.c
<span class="yellow">core</span>	 archive arduino:avr hooks.c
<span class="yellow">core</span>	 compile arduino:avr main.cpp
<span class="yellow">core</span>	 archive arduino:avr main.cpp
<span class="yellow">core</span>	 compile arduino:avr new.cpp
<span class="yellow">core</span>	 archive arduino:avr new.cpp
<span class="yellow">core</span>	 compile arduino:avr wiring.c
<span class="yellow">core</span>	 archive arduino:avr wiring.c
<span class="yellow">core</span>	 compile arduino:avr wiring_analog.c
<span class="yellow">core</span>	 archive arduino:avr wiring_analog.c
<span class="yellow">core</span>	 compile arduino:avr wiring_digital.c
<span class="yellow">core</span>	 archive arduino:avr wiring_digital.c
<span class="yellow">core</span>	 compile arduino:avr wiring_shift.c
<span class="yellow">core</span>	 archive arduino:avr wiring_shift.c
<span class="yellow">core</span>	 compile arduino:avr wiring_pulse.c
<span class="yellow">core</span>	 archive arduino:avr wiring_pulse.c
<span class="yellow">core</span>	 done 48/48
<span class="yellow">project</span>	 compile ArduinoVoltage.cpp
<span class="yellow">project</span>	 done 1/1
<span class="yellow">link</span>	 all together
<span class="yellow">link</span>	 done 1/1
<span class="yellow">obj-eep</span>	 objcopy eep
<span class="yellow">obj-hex</span>	 objcopy hex
<span class="yellow">obj-eep</span>	 done 1/1
<span class="yellow">obj-hex</span>	 done 1/1
<span class="yellow">size</span>	 determine compiled size
<span class="yellow">size</span>	 text 3706/30720 data 220/2048 eeprom 0
<span class="yellow">size</span>	 done 1/1
<span class="yellow">compile</span>	 done
</pre></div>

Sketch compilation, then upload. You can use `-p` (port) parameter to define port.
Or use `-b` (board) parameter to automatically guess port name ([limitations]()).

<div class="terminal"><pre>
<span class="prompt">$</span> <span class="cmd">cuwire upload -s samples/ArduinoVoltage/ArduinoVoltage.ino -b uno</span>
<span class="cuwire">cuwire</span> using runtime from <span class="path">/Applications/devel/Arduino.app/Contents/Java</span>
<span class="cuwire">cuwire</span> compilation of <span class="path">samples/ArduinoVoltage/</span>
build folder: <span class="path">/var/folders/r4/d4l8c_ts4rsdc670pdkbtr0m0000gp/T/ArduinoVoltage-cuwire-b7034700</span>
<span class="yellow">core</span>	 compile arduino:avr CDC.cpp
<span class="yellow">mkdir</span>	 done 24/24
...
<span class="yellow">compile</span>	 done
<span class="cuwire">cuwire</span> upload <span class="path">samples/ArduinoVoltage/</span> using port <span class="path">/dev/cu.usbmodem14541</span>
<span class="yellow">upload</span> done
</pre></div>

Serial monitor. You can use `-r` to define baudrate, `-p` (port) parameter to define port.
Or use `-b` (board) parameter to automatically guess port name ([limitations]()).

<div class="terminal"><pre>
<span class="prompt">$</span> <span class="cmd">cuwire console -b uno</span>
<span class="cuwire">cuwire</span> using runtime from <span class="path">/Applications/devel/Arduino.app/Contents/Java</span>
...
4708 mV
4688 mV
1
Now delay is 1 second
...
</pre></div>