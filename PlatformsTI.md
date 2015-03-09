---

layout: wiki-gui-page
permalink: /cli/PlatformsTI/

---

TODO: guide to add TI Launchpad support for cuwire and Arduino IDE 1.5+

## TI LaunchPads

Texas Instruments have its own library of development boards, called `launchpads`. Launchpads provided for two families — 16bit msp430 and 32bit ARM (Tiva, Stellaris).

### msp430 platform

[Panstamp](http://www.panstamp.com) made good work to provide msp430 support. Their solution (after some modifications) work perfectly for my MSP-EXP430G2.

Compile, upload, serial is fully functional.

TODO: add support for [panstamp](http://www.panstamp.com/product/197/) and [TE-CC430F51](http://www.ti.com/devnet/docs/catalog/thirdpartydevtoolfolder.tsp?actionPerformed=productFolder&productId=14260)

### ARM platform (Tiva, Stellaris)

Got stellaris working by borrowing energia's hardware folders, added [platform.txt](https://gist.github.com/apla/5f2bfdee93ed75139620)

1. add `platform.txt`
1. add `<board-name>.build.board=<board.name>` for every board within `boards.txt`

---

## Legacy msp430 info

Almost working solution from panstamp is [here](https://github.com/panStamp/panstamp).

 * http://www.panstamp.com
 * http://forum.arduino.cc/index.php?topic=267356.0
 * https://github.com/panStamp/panstamp/wiki/First%20steps
 * [bad variant](https://gist.github.com/apla/48d6613e614f57cbdec8)