# Introduction
This wiki provides some documentation on how I incorporated this battery monitor project into a 3D printed panel for my sailboat along with a [NMEA 2000 dashboard](https://github.com/magerbak/n2k_dashboard_esp32) using an identical ESP32-S3 board in the same panel.

CAD files were generated using [FreeCAD](https://www.freecad.org/) and printed using a Bambu Labs P1S using the generic PLA profile. Circuit diagrams were generated using [Fritzing](https://fritzing.org/). 

# Features and Requirements
The goal was to design something that could be left permanently connected to the boat batteries (or at least for an entire boating season) that would record enough history (7 days) that I could monitor how discharged my batteries were getting and how well the solar charger (and other charge sources) were keeping up. Adding current monitoring was deemed too expensive for this solution so the design relies on voltage sensing only.

* Idle power <2.5mA average when nav station panel power off.
* Active power <50mA when nav station panel power on.
* Monitor two separate 12V battery banks (engine and house).
* Assume AGM battery chemistry. Support for LiFePo4 not required.
* Accurate to <50mV or 0.4%
* Easily electrically isolated (switched) from batteries when needed.
* Fused to protect against any electrical faults in the device.
* A 2+" color display to graph and label voltages with sufficient resolution.
* Readable from 2-3' in any lighting conditions.
* Front panel buttons for user interface.
* Sufficient memory to store up to 7 days of history.
* Secure wiring connections, resistant to vibration.
* Full enclosure to protect from dust and loose wiring.
* Practical to occasionally connect a USB-C cable from a laptop for reprogramming.
* Practical to disconnect wiring, disassemble and reassemble major components as needed without re-soldering.
* Compact enough to share 5x5" panel with [NMEA 2000 dashboard](https://github.com/magerbak/n2k_dashboard_esp32).

# Design
Adafruit sells a cost-effective ESP32-S3 module with a built-in 1.8" TFT display and three buttons on the underside which seems like a reasonable platform for this design. The display is a little smaller than I would like, but the ESP32 has excellent low power support, Adafruit provides good documentation and the module is supported in the Arduino IDE which simplifies development. The Adafruit feather form-factor supports accessory plug-in 'wings' which conveniently provides a way to interface a prototype board for the discrete components in this design. 

Furthermore, the ESP32-S3 has a built in CAN controller which makes it suitable to use the same module for the NMEA 2000 dashboard mounted in the same panel. As an added bonus the ESP32-S3 supports WiFi and Bluetooth LE for possible future enhancements, although these are not used in the current design.

The ESP32-S3 module can be screwed into a 3D printed panel so the display and buttons face the front with an enclosure and snap-on lid on the back. The entire panel can then be mounted vertically at the nav station where it can be connected to the unswitched battery cables that are wired to the existing analog battery meter.

The nominal 12V battery voltage can be reduced to nominal 3.3V using resistor dividers to make it compatible with the ESP32-S3 inputs and a buck converter module can be used to step down the house battery to 5V that can be used to power the ESP32-S3 through a USB-C connector.

A single-throw, double-pole switch allows both the device to be disconnected from both battery banks when desired and an inline fuse can be used for protection. For simplicity, I opted to shrink-wrap the buck converter and connect it inline with the USB-C cable - arguably this cable should be secured using a zip-tie to minimize vibration.

To facilitate disassembly, the incoming battery wiring is secured using pluggable terminal blocks that are friction fit into 3D printed mounting 'arches'. Connections to the switch are made using spade connectors, and connections to the proto board are secured using 0.1" terminal blocks. The proto board itself inserts into dual headers on the ESP32-S3 feather board which provide enough friction to resist vibration. The USB-C power cable can be disconnected to allow a laptop to be connected for programming (although this requires a right angle cable and some dexterity once all the wiring is in place).

For a slightly more finished appearance, the ESP32-S3 module is mounted to the panel using screws into threaded inserts with cutouts for the recessed display and buttons. This requires printing actuators to drive the buttons and I opted for larger diameter pads that I super-glued onto the actuators. The button actuators are narrow and they are more fragile than I would like but the cramped spacing of the buttons made it challenging to make them larger.

To the right of the display is a reset button, which is left accessible through a pinhole.

# Performance and Testing
I iterated through multiple panel designs as I experimented with different button solutions and methods of routing and securing wiring inside the enclosure. I ended up with two completely duplicate assembled panels so I have one for the boat and the other for my workbench at home for development and testing. 

![PXL_20260223_203008868](https://github.com/user-attachments/assets/6db9046f-579f-4e1d-abe5-5402147e3ac4)

![PXL_20260223_203353139](https://github.com/user-attachments/assets/f24c1395-e68b-4b28-8501-88c33141fe7b)

Note: the ESP32-S3 module at the top of the second photo is for the NMEA 2000 dashboard (unrelated to the battery monitor). Also the layout of components on the proto board is slightly different than how I documented it in the Fritzing breadboard diagram.

I documented the power consumption data I measured in the [README](https://github.com/magerbak/battery_monitor). I think it could probably be improved upon, but the performance is already several times better than needed for my requirements. One enhancement I am considering is adding a separate switched 12V signal from the nav station panel as a wake-up source, so I can keep the battery monitor in active mode as long as the main panel is on (ie when I'm on the boat).

The ESP32 ADCs are a bit quirky and the APIs have been completely redesigned over the years which makes for confusing research. The upshot is that even with the maximum 11dB of input attenuation configured the suggested input range is 0-3100mV, but the ADC is quite non-linear above 2500mV. There is also significant accuracy variation from part to part. Fortunately, the ESP32-S3 is calibrated at the factory and the latest Espressif libraries support curve fitting the raw ADC readings using the calibration coefficients stored in flash to compensate for most of these issues. The Arduino ESP32 library wraps this whole process in a convenient single API call. 

The Espressif documentation also recommends the use of a 100nF decoupling capacitor as well as averaging multiple samples to smooth the results. Combining all these factors yielded voltages within 1.5% of my digital multimeter (which supposedly has 0.5% accuracy). As a result I added a custom calibration feature to the user interface of the battery monitor that makes it possible to adjust the voltage readings until they match a trusted external measurement and then that adjustment is saved persistently in flash. With this extra adjustment, voltage readings in the monitor matched my multimeter within 30mV across the range of 11-15V. I have yet to test how well this accuracy is maintained at different temperatures.

I played around with the user interface a bit to improve readability. The battery voltages are color coded based on percent state of charge so it's easy to tell at a glance when a battery is below 70% or 50%. I also added some options for configuring how the history page is displayed (I intend to make those options persistent in the future).

One area where the design fell short of my initial requirements is how much history is recorded. The ESP32-S3 only preserves 8KB of RAM while in deep sleep mode, so the current implementation is limited by how much data can be stored in this memory. It would be possible to get to 7 days of history by increasing the number of samples recorded and decreasing the sample rate (e.g. to every 15mins) but at some point the loss of short term detail might be an annoyance. A more involved solution would be to store additional history in flash but this is non-trivial to do if you want to minimize excessive writes to flash (to avoid premature failure of the flash).

# CAD files
![NavDeskComoPanel_Front](https://github.com/user-attachments/assets/358348c6-adb2-4938-9106-c9f047141e28)

![NavDeskComoPanel_Back](https://github.com/user-attachments/assets/e40b1196-638e-45c5-a037-66f663e9bf7a)

* [FreeCAD project](https://github.com/magerbak/battery_monitor/raw/refs/heads/main/assets/NavDeskComboPanel.FCStd)
* [NavDeskComboPanel-Panel.step](https://github.com/magerbak/battery_monitor/raw/refs/heads/main/assets/NavDeskComboPanel-Panel.step)
* [NavDeskComboPanel-Panel.stl](https://github.com/magerbak/battery_monitor/raw/refs/heads/main/assets/NavDeskComboPanel-Panel.stl)
* [NavDeskComboPanel-Lid.step](https://github.com/magerbak/battery_monitor/raw/refs/heads/main/assets/NavDeskComboPanel-Lid.step)
* [NavDeskComboPanel-Lid.stl](https://github.com/magerbak/battery_monitor/raw/refs/heads/main/assets/NavDeskComboPanel-Lid.stl)
* [NavDeskComboPanel-ButtonActuator.step](https://github.com/magerbak/battery_monitor/raw/refs/heads/main/assets/NavDeskComboPanel-ButtonActuator.step)
* [NavDeskComboPanel-ButtonActuator.stl](https://github.com/magerbak/battery_monitor/raw/refs/heads/main/assets/NavDeskComboPanel-ButtonActuator.stl)
* [NavDeskComboPanel-ButtonActuatorPad.step](https://github.com/magerbak/battery_monitor/raw/refs/heads/main/assets/NavDeskComboPanel-ButtonActuatorPad.step)
* [NavDeskComboPanel-ButtonActuatorPad.stl](https://github.com/magerbak/battery_monitor/raw/refs/heads/main/assets/NavDeskComboPanel-ButtonActuatorPad.stl)

I attempted to parameterize the dimensions of the panel (see the Globals spreadsheet in FreeCAD) but the panel went through many redesigns and I wasn't always diligent about defining everything from these parameters - so if you change dimensions, don't expect everything to necessarily work flawlessly, but hopefully this will save you some time. If you are importing the STEP files into Fusion or another CAD package then I think parametric values are lost.


# Schematics
<img width="1199" height="480" alt="BatteryMonitor_bb" src="https://github.com/user-attachments/assets/93f36f0d-6665-435a-ad70-bcd28b507360" />
<img width="1207" height="593" alt="BatteryMonitor_schem" src="https://github.com/user-attachments/assets/799f4680-9727-4474-a053-dbd9b83b27fc" />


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
* About 120g of PLA filament.

Not included above are: several feet of 16 AWG stranded wire connecting to each battery and ground bus, 20 AWG and 22 AWG wire used between terminal blocks and on the proto board, spade connectors for 18-22 AWG wire to connect to the switch, heat-shrink tubing for covering the buck converters after they were wired up, resistors and capacitors used for the voltage dividers.

For development you will also want a right angle USB cable (https://a.co/d/j00IUH1) to connect your laptop to the ESP32-S3 board.





