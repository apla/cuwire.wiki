---

layout: wiki-cli-page
permalink: /cli/Guide/

---

# Cli guide

## Installation

Please install using npm

`npm install -g cuwire`

## Usage

``` sh
cuwire compile -b <board name>
cuwire upload -b <board name> -p
cuwire ports
cuwire boards
```

## Set Arduino Install Location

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
