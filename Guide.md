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
cuwire upload -b <board name> -p
cuwire ports
cuwire boards
```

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
<span class="prompt">$</span> <span class="cmd">node cli.js build</span>
<span class="cuwire">cuwire</span> <span class="err">no runtimes found #noRuntimesErr</span>
</pre></div>

Board list command.

<div class="terminal"><pre>
<span class="prompt">$</span> <span class="cmd">node cli.js boards</span>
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
<span class="prompt">$</span> <span class="cmd">node cli.js ports</span>
<span class="cuwire">cuwire</span> using runtime from <span class="path">/Applications/devel/Arduino.app/Contents/Java</span>
<span class="cuwire">cuwire</span> serial ports available:
<span class="path">/dev/cu.Bluetooth-Incoming-Port</span>
<span class="path">/dev/cu.Bluetooth-Modem</span>
<span class="path">/dev/cu.wchusbserial14520</span> 0x1a86:0x7523
<span class="path">/dev/cu.usbmodem14541</span> 0x2341:0x0043 <span class="path">Arduino Uno</span> #752323334353519072E1 <span class="yellow">Arduino (www.arduino.cc)</span>
<span class="path">/dev/cu.SLAB_USBtoUART</span> 0x10c4:0xea60  #00897CA6 <span class="yellow">Silicon Labs</span>
<span class="path">/dev/cu.usbserial-DC008W8T</span> 0x0403:0x6015  #DC008W8T <span class="yellow">FTDI</span>
</pre></div>
