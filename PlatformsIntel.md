---

layout: wiki-cli-page
permalink: /cli/PlatformsIntel/

---

![intel](intel.svg)

## Platform: Intel SoC

In 2013, Intel released Galileo, x86 developer board. This board have preinstalled yocto linux
with userspace program, allowing to use hardware pins.

Later, Intel released Galileo update and Edison — much smaller hardware platform.

For that boards Intel released modified [Arduino IDE 1.5.3](http://www.intel.com/content/www/us/en/do-it-yourself/downloads-and-documentation.html).

### How To:

To install support package for Intel Galileo and Edison into `cuwire`, please follow this steps:

1. Download [Intel customized Arduino IDE](http://www.intel.com/content/www/us/en/do-it-yourself/downloads-and-documentation.html);
2. Run `cuwire platform import intel <path to Intel's Arduino IDE>`

After import in Intel's Arduino IDE you'll see two Galileo/Edison menu. This is cannot be fixed at this time.

### Boards

#### Galileo

Compilation works fine. To check sketch run I need to
[solder serial cable](https://www.google.com/search?num=50&rls=en&q=weird+intel+galileo+3.5+jack);
[diy cable community guide](https://communities.intel.com/message/208514#208514).

#### Edison

