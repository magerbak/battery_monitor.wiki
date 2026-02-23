# Introduction
This wiki provides some documentation on how I incorporated this battery monitor project into a 3D printed panel for my sailboat along with a NMEA 2000 dashboard using an identical ESP32-S3 board in the same panel.

CAD files were generated using [FreeCAD](https://www.freecad.org/) and printed using a Bambu Studio P1S using the generic PLA profile. Circuit diagrams were generated using [Fritzing](https://fritzing.org/). 

# CAD files
TBA:
* Panel and enclosure
* Enclosure lid
* Button actuators and button pads

# Schematics
TBA:
* Fritzing diagram for ESP32-S3 reverse TFT feather, proto wing with voltage dividers, terminal connectors, 12V to 5V USB converter, fuses and DPST switch.

# Bill of materials

* Inline fuse holder and 0.2A fuse (https://a.co/d/azGic2q)
* 12V to 5v buck converter (https://a.co/d/hKFT7bm)
* Right angle USB pigtail cable (https://a.co/d/8PGnWIM)
* ESP32-S3 reverse TFT feather (https://www.adafruit.com/product/5691)
* Threaded inserts (https://a.co/d/ccfjFki)
* M2.5 screws (https://a.co/d/eZrYRCV)
* M2 screws (https://a.co/d/0XttaWE)
* DPST switch (https://a.co/d/cTMVo0a)
* Proto feather wing with stacking headers (https://www.adafruit.com/product/2884, https://www.adafruit.com/product/2886)
* 2-pin pluggable connectors (https://a.co/d/jiNAvnU)
* 0.1” PCB mounted terminal blocks (https://a.co/d/74PrKpq)

Not included above are: several feet of 16 AWG stranded wire connecting to each battery and ground bus, 20 AWG and 22 AWG wire used between terminal blocks and on the proto board, spade connectors for 18-22 AWG wire to connect to the switch, heat-shrink tubing for covering the buck converters after they were wired up, resistors and capacitors used for the voltage dividers.

For development you will also want a right angle USB cable (https://a.co/d/j00IUH1) to connect your laptop to the ESP32-S3 board.





