Stuff for Book8088 i've made :)

* 3-Demon.exe

  3-Demon with fixed int 1Ch handler

* 3-Demon_MartyPC.exe

  3-Demon with changes to test on MartyPC

* 866_fontXXX.png

  PNG source for Cyrillic 866 character set

* BOOK_BUG.COM 

  Garbles colors in 80x25 text mode on Book V1. Shows a bug in LCD firmware.

* FDDFAIL

  On original Book BIOS any floppy access results in awfully long wait times, as FDC not there, for example starting Defender of Crown takes ages. This TSR sets int 13h to fail early on floppy access.

* INT1C

  3-Demon fix again, this time via int 1Ch wrapper

* MODE12H

  Test for 640x480x16 VGA mode. Fails on Book V1/V2 with CGA LCD firmare.

* PALTSR2

  V2 of my very-very old TSR to switch CGA colors on the fly with CTRL+~ combo

* PALTSR3

  V3 of PALTSR, now with 80x25 textmode reset function on same keycombo, does seem to center screen right most of time, though not a 100% hit.

* bios-book8088-xtide

  The very first build of 8088_bios with timer and Turbo Basic fixups

* CGA

  Simply detects CGA card presence. Side product of testing headless mode on Book

* cga866

  ROM for CGA with Cyrillic characters

* ch375

  Test for USB CH375 chip functionality. Use it with USB stick containing floppy image.

* dmaen

  Enables memory DMA refresh. [Look here](https://martypc.blogspot.com/2023/09/hacking-book8088-for-better-accuracy.html)

* dumpbios

  Dumps BIOS :)

* ch_int13h

  Test TSR for USB floppy emulation. Takes over all requests to drive 0 and writes int 13h function accessed on the topleft corner. Installs only if USB drive present.