# Hardware Documentation
The text found on this page was copied and proofread from [here](https://web.archive.org/web/20120419155514/http://gp2xwiz.co.uk/wiki/Hardware_documentation#Overview) on the Wayback Engine.

Datasheets and documents can all be found [here](https://www.gp2x.dev/), and are personally backed up for posterity in case that website ever ceases to exist.
## Overview
The GP2X Wiz is based around a MagicEyes Pollux SoC (system-on-a-chip). This integrates most of the required processing hardware into one convenient package, including CPU, NAND/SD interface, USB and video signal generation.
## Pollux
[[/images/pollux-synoptic.jpeg|alt=pollux-diagram]]
  
The main chip in the Wiz is the Pollux, also known as the LF1000 used in the Leapfrog Leapster machine. Full hardware documentation has been leaked by various individuals since the Wiz release.
* [Pollux Databook 0.91](https://www.gp2x.dev/archives/docs/wiz/POLLUX%20Databook%20Rev0%5b1%5d.91.pdf)
## CPU
The only CPU in the Wiz is the ARM926EJ-S (ARMv5) found within the Pollux. This is by default clocked at 533MHz, though altering the clock speed is possible in software to under-or-overclock with little risk.
## MLC
The MLC, or Multi Layer Controller, is the part of the Pollux which assembles image data into the final stream sent to the display via the DPC. There are two MLCs, which allows for TV-out displaying a different image to the built-in display.
It provides two RGB layers (supporting a wide variety of color formats, including indexed ones), and a single YUV 420 video layer. The layers can be resized, and moved around the screen freely, and the video layer can be placed either above, between, or below the RGB layers. Hardware alpha blending is supported between the layers, and on the RGB layers. Color-key-masking can be utilized to give transparency or inversion. The video layer can scale its source image, and optionally apply a bilinear filter.
## 3D
3D hardware is provided, and can be accessed through the closed-source OpenGL ES 1.1 Lite implementation provided by MagicEyes, or directly (the basics of the hardware have been reverse engineered, and it is now known how to render transformed, textured polygons, but this is a work in progress).
* [MagicEyes OpenGL ES 1.1 Lite specification](https://www.gp2x.dev/archives/docs/wiz/OpenGLES_lite_POLLUX_spec_eng.pdf)
## RAM
64MB of RAM in the Wiz, 16MB of which are reserved for framebuffers, sound buffers, and the 3D hardware.
## Screen
The Wiz uses a Taiwanese C0283QGLC-T 2.8", 320x240 [[AMOLED|Documentation:-OLED]] module. This is driven by a Samsung S6E63D6 display driver, which in turn receives data from the Wiz. The screen has a resistive touchscreen overlay, which is connected directly to the Pollux. Display backlight is connected to PWM0 on the Pollux, and setting the timings for this will alter the brightness.
* [AMOLED module datasheet](https://www.gp2x.dev/archives/docs/wiz/CMEL_C0283QGLC-T_2.8.pdf)
* [Display driver datasheet](https://www.gp2x.dev/archives/docs/wiz/Data%20Sheet_S6E63D6X_2p4_2p8_REV1%5b1%5d.10_20071105.pdf)
## Controls
The controls are connected to GPIO lines on the Pollux. To access the data, you need to read from the appropriate GPIO port, and apply a mask to check each individual button.
## EXT
The EXT uses a Samsung phone connector, and is used to charge and connect the devices to a PC in order to use USB networking, or to transfer files. It also provides two UART ports, JTAG, TV-out, and USB host. A full, confirmed pinout is not yet available, although most of the pins have been identified.
* [Source of EXT connectors with all pins](https://multi-com.eu/,details,id_pr,1307,key,lg-8xxx-40xx-7020-c1200-connector.html#ratingsSection)