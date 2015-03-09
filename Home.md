---

layout: wiki-cli-page
permalink: /cli/

---

# cli guide

`cuwire` cli is available for Mac, Windows and Linux.

## Installation

`cuwire` require to have installed:

 * [Arduino IDE 1.5 or later](http://arduino.cc/en/Main/Software)
 * [nodejs](http://nodejs.org)

Please install all above if you don't have it installed already.
Then, open terminal app and launch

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

Basic commands is `compile`, `upload`, `ports`, `boards`

For example, to compile and upload your sketch to plugged in Arduino Uno,
go to sketch folder and run:

``` sh
cuwire upload -b uno
```

You can see detailed guide and more examples at [Usage](Usage)
section of documentation

## [Usage](Usage)

How to use command line utility

## [Preferences](Preferences)

Describes settings. You can set Arduino IDE custom location and per-folder sketch settings.

## [Platforms](Platforms)

Supported and tested platforms, list of new platforms to check.

![atmel](atmel.svg)
![nordic semi](nordicsemi.svg)
![texas instruments](ti.svg)
![intel](intel.svg)
![stm](stm.svg)
![freescale](freescale.svg)

## [Build Process](Build)

Details on build process, differences between Arduino IDE build process and cuwire.

## [How To](HowTo)

## [To Do](ToDo)
