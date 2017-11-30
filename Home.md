![](https://github.com/FPGAwars/icezum/raw/master/wiki/AlhambraFestivales-curdiales.png)

# ICEZUM Alhambra board

![](https://github.com/FPGAwars/icezum/raw/master/wiki/V1.1-RC1/icezum-alhambra-v1.1.jpg)

OpenFPGA development made easy. If your are interested in getting one board, please go to [AlhambraBits](https://alhambrabits.com/buy/)

## Features

* FPGA development board ([iCE40HX1K-TQ144](https://github.com/Obijuan/open-fpga-verilog-tutorial/raw/master/tutorial/doc/iCE40LPHXFamilyDataSheet.pdf) from lattice)
* Open hardware
* Compatible with the [opensource icestorm toolchain](http://www.clifford.at/icestorm/), by Clifford Wolf
* Multiplatform: Linux / Mac / Windows
* Arduino like board: similar pinout than Arduino one / [BQ zum](https://store.bq.com/es/placa-zum-core).
* You can Reuse most of available Arduino / Zum shields
* Control your robots / printbots from an FPGA
* 12 MHZ MEMS oscillator
* ON/OFF switch (turn off your mobile robot easily)
* Input power voltage: 6 - 17v
* Max input current: 3A (Perfect for powering your robots)
* **20 Input/output 5v pins**
* 8 Input/Output 3.3V pins
* USB micro-B connector for programming the FPGA from the PC (same than zum board)
* FTDI 2232H USB device allows FPGA programming and UART interface to a PC
* Reset pushbutton
* 8 general purpose leds (user leds)
* 2 general purpose pushbuttons
* TX/RX leds
* Configuration in process led
* 4 analogue inputs though I2C bus
* Hardware protection against short-circuits, reverse polarity and so on

## Introduction

This board is about **exploring the opensource side of the FPGAs**. We know that there are more powerful FPGAs. We know that the are very very very amazing software tools that can do a lot of stuff... but they are not opensource. So, if you like the freedom too, this board is for you

## Pictures
| Image      |  Description
|------------|--------------
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/2016-03-04-Mounting-first-prototype/icezum-alhambra-1.jpg" width="400px">| First prototype built
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/2016-03-04-Mounting-first-prototype/icezum-alhambra-2.jpg" width="400px"> | First prototype
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/2016-03-04-Mounting-first-prototype/Icezum-alhambra-test-1.jpg" width="400px"> | Easy connection of sensors/actuators. Example: a servo, a led, a pushbutton and a buzzer
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/2016-03-04-Mounting-first-prototype/Icezum-alhambra-test-3.jpg" width="400px"> | Connecting a 3D printed servo gripper
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/2016-03-04-Mounting-first-prototype/Icezum-alhambra-test-5.jpg" width="400px"> | IceZUM Alhambra controlling a path follower robot
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/Icezum-rev1-1607-img1-peq.png" width="400px"> | Render [3D view](https://github.com/FPGAwars/icezum/raw/master/wiki/Icezum-rev1-1607-img1-peq.png)
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/Icezum-rev1-1607-img2-peq.png" width="400px"> | Render [Top view](https://github.com/FPGAwars/icezum/raw/master/wiki/Icezum-rev1-1607-img2-peq.png)
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/Icezum-rev1-1607-img3.png" width="400px"> | Render [Bottom view](https://github.com/FPGAwars/icezum/raw/master/wiki/Icezum-rev1-1607-img3.png)

## Videos

Examples of use of the IceZUM Alhambra board. All of them are hardware: there is no cpu, no software, no libraries, just **plain hardware on the FPGA** :-)

| Image      |  Description
|------------|--------------
| [![Click to see the youtube video](http://img.youtube.com/vi/bUcx40qEDa8/0.jpg)](https://www.youtube.com/watch?v=bUcx40qEDa8) | Playing the imperial march :-) ([VIDEO](https://www.youtube.com/watch?v=bUcx40qEDa8))
| [![Click to see the youtube video](http://img.youtube.com/vi/jl3YkZW0auc/0.jpg)](https://www.youtube.com/watch?v=jl3YkZW0auc) | Opening and closing a 3D printer gripper with a pushbutton ([VIDEO](https://www.youtube.com/watch?v=jl3YkZW0auc))
| [![Click to see the youtube video](http://img.youtube.com/vi/2n8cxCQ_c8o/0.jpg)](https://www.youtube.com/watch?v=2n8cxCQ_c8o) | Testing an IR sensor ([VIDEO](https://www.youtube.com/watch?v=2n8cxCQ_c8o))
| [![Click to see the youtube video](http://img.youtube.com/vi/WqHZbmAPIW4/0.jpg)](https://www.youtube.com/watch?v=WqHZbmAPIW4) | A 3D-printed robot following a black path ([VIDEO](https://www.youtube.com/watch?v=WqHZbmAPIW4))
| [![Click to see the youtube video](http://img.youtube.com/vi/6I5Z70eewrg/0.jpg)](https://www.youtube.com/watch?v=6I5Z70eewrg) | Locomotion of a 3D-printed caterpillar-like robot ([VIDEO](https://www.youtube.com/watch?v=6I5Z70eewrg))
| [![Click to see the youtube video](http://img.youtube.com/vi/gyDDh6DRrR0/0.jpg)](https://www.youtube.com/watch?v=gyDDh6DRrR0&index=8&list=PLmnz0JqIMEzX_SxjqFGRcvNZhgstKXkij) | Verilog-to-Bitstream Flow for iCE40 FPGAs in an ubuntu phone ([VIDEO](https://www.youtube.com/watch?v=gyDDh6DRrR0&index=8&list=PLmnz0JqIMEzX_SxjqFGRcvNZhgstKXkij))
| [![Click to see the youtube video](http://img.youtube.com/vi/VZ_IasmPMYM/0.jpg)](https://www.youtube.com/watch?v=VZ_IasmPMYM) | Rasty! 8 3D-printable Alhambra-led boards connected to the Icezum Alhambra V1.1 ([VIDEO](https://www.youtube.com/watch?v=VZ_IasmPMYM))

## Shields and Peripherals

### Alhambra-led Board

* [Alhambra-led Github Repo](https://github.com/FPGAwars/alhambra-led/wiki)
* **Description**: Board with a led for connecting directly to the male 3-pins headers. The PCB is 3D printed

| Image      |  Description
|------------|--------------
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/Peripherals/alhambra-led-2.png" width="400px"> | The Alhambra-led board
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/Peripherals/alhambra-led-3.jpg" width="400px"> | One Alhambra-led connected to the Icezum Alhambra
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/Peripherals/alhambra-led-4.jpg" width="400px"> | Rasty: 8 Alhambra-leds connected to the board :-)

## Pinout

* **Pinout**: ([PNG](https://github.com/FPGAwars/icezum/raw/master/doc/pinout/icezum-pinout.png))([SVG](https://github.com/FPGAwars/icezum/raw/master/doc/pinout/Icezum-alhambra-pinout.svg))([PDF](https://github.com/FPGAwars/icezum/raw/master/doc/pinout/icezum-pinout.pdf))

![](https://github.com/FPGAwars/icezum/raw/master/doc/pinout/icezum-pinout.png)


## Design source files
All the **design files** are locate in the [github repo](https://github.com/FPGAwars/icezum): schematics, PCB, BOM and GERBER files for manufacturing

## Footprints and 3D models

All the 3D models have been designed using the opensource tool [Freecad](http://www.freecadweb.org/). In this table you can see the 3D components, the step files and their **sources in Freecad**.  All the sources are located in the [Freecad Parts library](https://github.com/FreeCAD/FreeCAD-library)

| 3D component |  Footprint |   Step  | Freecad  | Description
|--------------|------------|---------|----------|-------------
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/C_0402-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/C_0402-footprint.png" width="200px"> |        [C_0402.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/C_0402.step)  | [C_0402.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/capacitors/smd/C_0402.fcstd) | SMD capacitor
| <img src="https://github.com/FPGAwars/icezum/raw/69fdcb15a7aceb848f183d0d624d8274737c5b4b/wiki/V1.0K/3D-components/C_0603-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/C_0603-footprint.png" width="200px"> |  [C_0603.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/C_0603.step)  | [C_0603.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/capacitors/smd/C_0603.fcstd) | SMD capacitor
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/C_1206-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/C_1206-footprint.png" width="200px"> |  [C_1206.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/C_1206.step)  | [C_1206.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/capacitors/smd/C_1206.fcstd) | SMD capacitor
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/SOD-323-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/SOD-323-footprint.png" width="200px"> |  [SOD-323.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/SOD-323.step)  | [SOD-323.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/diodes/smd/SOD-323.fcstd) | SMD Diode
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/LED_0603-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/LED_0603-footprint.png" width="200px"> |  [LED_0603.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/LED_0603.step)  | [LED_0603.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/LED/LED_0603.fcstd) | SMD Led
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/DO-214AC-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/DO-214AC-footprint.png" width="200px"> |  [DO-214AC.step.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/DO-214AC.step)  | [DO-214AC.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/diodes/smd/DO-214AC.fcstd) |Protection, Bidirectional Transient suppression Diode
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/SOT-23-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/SOT-23-footprint.png" width="200px"> |  [SOT23-3.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/SOT23-3.step)  | [SOT23-3.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/mosfet/smd/SOT23-3.fcstd) | Mosfet
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/F_1812-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/F_1812-footprint.png" width="200px"> |  [F1812-505k.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/F1812-505k.step)  | [f1812-505k.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/fuses/smd/f1812-505k.fcstd) | PTC Resettable Fuse
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/SOT-563-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/SOT-563-footprint.png" width="200px"> |  [SOT-563.step.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/SOT-563.step)  | [SOT-563.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/IC/smd/SOT-563.fcstd) | Protection, USB ESD
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/USB_micro-B-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/USB_micro-B-footprint.png" width="200px"> |  [USB-micro-B.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/USB-micro-B.step)  | [USB-micro-B.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/USB-connectors/smd/USB-micro-B.fcstd) | Connector, USB Micro B
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/1x6-pin-header-2.54mm-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/1x6-pin-header-2.54mm-footprint.png" width="200px"> |  [1x6-pin-header.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/1x6-pin-header-2.54mm.step)  | [1x6-pin-header.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/headers/1x6-male-pin-header.fcstd) | 1x6 pin Header 2.54mm
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/1x6-socket-header-2.54-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/1x6-socket-header-2.54-footprint.png" width="200px"> |  [1x6-socket-h.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/1x6-socket-header-2.54mm.step)  | [1x6-socket-h.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/headers/1x6-female-pin-header.fcstd) | 6 pin Socket Header 2.54mm
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/1x10-socket-header-2.54-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/1x10-socket-header-2.54-footprint.png" width="200px"> |  [1x10-socket-h.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/1x10-socket-header-2.54mm.step)  | [1x10-socket-h.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/headers/1x10-female-pin-header.fcstd) | Connector, 10 pin Socket Header
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/1x8-socket-header-2.54-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/1x8-socket-header-2.54-footprint.png" width="200px"> |  [1x8-socket-h.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/1x8-socket-header-2.54mm.step)  | [1x8-socket-h.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/headers/1x8-female-pin-header.fcstd) | 8 pin Socket Header 2.54mm
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/1x8-pin-header-2.54mm-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/1x8-pin-header-2.54mm-footprint.png" width="200px"> |  [1x8-pin-header.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/1x8-pin-header-2.54mm.step)  | [1x8-pin-header.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/headers/1x8-male-pin-header.fcstd) | 1x8 pin Header 2.54mm
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/1x4-pin-header-2.54mm-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/1x6-pin-header-2.54mm-footprint.png" width="200px"> |  [1x4-pin-header.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/1x4-pin-header-2.54mm.step)  | [1x4-pin-header.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/headers/1x4-male-pin-header.fcstd) | Connector, 1x4 pin Header 2.54mm
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/jack_2.1-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/jack_2.1-footprint.png" width="200px"> |  [jack-2.1mm.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/jack-2.1mm.step)  | [jack-2.1.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/power-connectors/jack_DC_2.1mm_PCB.fcstd) | Connector, Power, DC Power Jack
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/2x4-pin-header-2.54mm-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/2x4-pin-header-2.54mm-footprint.png" width="200px"> |  [2x4-pin-header.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/2x4-pin-header-2.54mm-yellow.step)  | [2x4-pin-header.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/headers/2x4-male-pin-header.fcstd) | Connector, 8 pin Dual Header 2.54mm
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/1x3-pin-header-2.54mm-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/1x3-pin-header-2.54mm-footprint.png" width="200px"> |  [1x3-pin-header.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/1x3-pin-header-2.54mm.step)  | [1x3-pin-header.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/headers/1x3-male-pin-header.fcstd) | Connector, Jumper,3 pin Male Header 2.54mm
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/L_0805-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/L_0805-footprint.png" width="200px"> |  [L_0805.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/L_0805.step)  | [L_0805.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/Inductors/smd/L_0805.fcstd) | Inductor SMD
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/L_0603-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/L_0603-footprint.png" width="200px"> |  [L_0603.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/L_0603.step)  | [L_0603.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/Inductors/smd/L_0603.fcstd) | Inductor SMD
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/L_4040-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/L_4040-footprint.png" width="200px"> |  [L_4040.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/L_4040.step)  | [L_4040.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/Inductors/smd/L_4040.fcstd) | Inductor SMD
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/DFN-2523-6-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/DFN-2523-6-footprint.png" width="200px"> |  [DFN2523-6.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/DFN2523-6.step)  | [DFN-2523-6.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/IC/smd/DFN-2523-6.fcstd) | P-Channel MOSFET, 6 pin
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/R_0402-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/R_0402-footprint.png" width="200px"> |  [R_0402.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/R_0402.step)  | [R_0402.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/resistors/smd/R_0402.fcstd) | Resistor, SMD
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/R_Array_4x0603-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/R_0402-footprint.png" width="200px"> |  [R_Array_4x0603.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/R_Array_Convex_4x0603.step)  | [R_Array4x0603.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/resistors/smd/R_Array_4x0603.fcstd) | Array of 4xResistors, SMD
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/SW_smd_60x3.8-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/SW_smd_60x3.8-footprint.png" width="200px"> |  [sw_smd_6.0x3.8.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/sw_smd_6.0x3.8.step)  | [sw_smd_6x3.8.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/Electronic%20Button/smd/sw_smd_6.0x3.8.fcstd) | Micro miniature pushbutton Surface Switch
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/slide-sw-spdt-right-angle-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/slide-sw-spdt-right-angle-footprint.png" width="200px"> |  [slide-sw-spdt.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/slide-sw-spdt-right-angle.step)  | [slide-sw-spdt.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/switches/through-hole/slide-sw-spdt-right-angle.fcstd) | SPDT Switch, Right Angle
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/SW_vert_tht_7.5x6x6.5-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/SW_vert_tht_7.5x6x6.5-footprint.png" width="200px"> |  [sw-vert-tht.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/sw-vert-tht-7.5x6x6.5.step)  | [sw-vert-tht.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/Electronic%20Button/through-hole/pushbutton-right-angle.fcstd) | Micro miniature pushbutton Surface Switch
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/TQFP-144_IPC-MD-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/TQFP-144_IPC-MD-footprint.png" width="200px"> |  [TQFP-144-iCE40.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/TQFP-144-iCE40.step)  | [TQFP-144-IPC.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/IC/smd/TQFP-144-IPC-MD.fcstd) | iCE40 HX1K Series FPGA
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/DFN-8-6X5mm-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/DFN-8-6X5mm-footprint.png" width="200px"> |  [DFN-8-6x5mm.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/DFN-8-6x5mm.step)  | [DFN-8-6x5mm.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/IC/smd/DFN-8-6x5mm.fcstd) | NOR Flash Memory, serial
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/FTDI-QFN-64-footprint-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/FTDI-QFN-64-footprint.png" width="200px"> |  [FTDI_QFN-64.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/FTDI_QFN-64.step)  | [FTDI-QFN-64.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/IC/smd/FTDI-QFN-64.fcstd) | Dual High Speed USB to Multipurpose UART/FIFO IC
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/Xtal-3_2x2_5-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/Xtal-3_2x2_5-footprint.png" width="200px"> |  [Xtal-3_2x2_5.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/Xtal-3_2x2_5.step)  | [xtal-3_2x2_5.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/IC/smd/xtal-3_2x2_5.fcstd) | Oscillator, Low-Power CMOS
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/MSOP-8_3x3mm_Pitch0.65mm-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/MSOP-8_3x3mm_Pitch0.65mm-footprint.png" width="200px"> |  [MSOP-8_3x3mm.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/MSOP-8_3x3mm_Pitch0.65mm.step)  | [MSOP-8.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/IC/smd/MSOP-8.fcstd) | EEPROM, 2K Microwire Compatible Serial
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/VQFN16-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/VQFN16-3D.png" width="200px"> |  [PVQFN16.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/PVQFN16.step)  | [PVQFN16.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/IC/smd/PVQFN16.fcstd) | Voltage Translator, Hex
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/QFN16-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/QFN16-footprint.png" width="200px"> |  [QFN16.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/QFN16.step)  | [QFN16.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/IC/smd/QFN16.fcstd) | ADC Converter, 12-Bit, 4-Ch, I2C
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/VQFN20-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/VQFN20-footprint.png" width="200px"> |  [PVQFN20.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/PVQFN20.step)  | [PVQFN20.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/IC/smd/PVQFN20.fcstd) | Voltage Level Translator
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/DFN-3030-8-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/DFN-3030-8-footprint.png" width="200px"> |  [DFN_3030-8.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/DFN_3030-8.step)  | [DFN_3030-8.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/IC/smd/DFN-3030-8.fcstd) | LDO Regulator, 8 pin
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/WSON-6-3D.png" width="200px"> |  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/V1.0K/3D-components/WSON-6-footprint.png" width="200px"> |  [WSON-6.step](https://github.com/FPGAwars/icezum/raw/master/src-kicad/packages3d/WSON-6.step)  | [WSON-6.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/IC/smd/WSON-6.fcstd) | LDO Regulator, 6 pin

## FAQs

* **I am new to FPGAs. Is this board ok for me?**  
Absolutely. This board is intended for people that never has designed a digital circuit and want to learn the basics. Learn how to create simple combinational circuits for controlling robots. Learn how the counters, pwm units, uarts and other devices works, using easy to plug sensors and actuators. Learn to think in a "hardware way" instead of software way. Synthesize your own small processors. This board is about learning digital electronics easily, **using only opensource tools**.

* **Why are you using Lattice ICE40 FPGA instead of the very well known ones from Xilinx or Altera?**  
Because the ICE40 family from Lattice is (currently) **the only one that has a fully opensource toolchain**. Have a look at the [Icestorm project](http://www.clifford.at/icestorm/) by **Clifford Wolf**. We really believe that this project is going to change everything. This is like the gcc toolchain for the hardware world

* **Why are you using the horrible arduino pinout?**  
Just for reusing some already made shields. This board is about learning, not creating a new "standard". There are hundreds of already working arduino shields. Why not reusing them? Designing hardware for using these shields would be fun. In addition, the IceZUM Alhambra has three-pin connectors to attach directly servos or sensors easily, without having to plug shields.

* **Where are the rest of the FPGA I/O pins?**  
They are gone. For teaching digital electronics and learning with small projects we think that 20 I/O pins are more than enough

* **I know nothing about HDL languages. Is there any software I can use for uploading hardware into the board?**  
Yes. We are working on the [Icestudio tool](https://github.com/FPGAwars/icestudio). It is an opensource multiplatform tool (releases under the GPL license). Currently is very limited but we are improving it so that people can learn the basis of digital design. And the community can modify it.

* **I want to develop some cores, but using HDL languages. Is it possible?**  Of course. You can directly write your programs in Verilog and use the Icestorm toolchain for synthesizing and uploading the hardware. If you are not a beginner, you can choose the tools you want

* **I know VHDL language and do not want to use Verilog**  
Currently, the Icestorm toolchain only supports verilog. But as these is an opensource project, we are sure that the community will support it in the future

* **But for learning and making simple circuits is better to use an CPLD. Why using an FPGA?**  
Because we do not know of any CPLD with an fully opensource toolchain. For educational purposes, we think that the software should be opensource

* **Why should I prefer the IceZUM board instead of [Papilio](http://papilio.cc/), that is much more powerful?**
Because the Papilio boards are based on Xilinx FPGAs, that **do NOT have opensource tools** for generating the bitstreams. You need the propietary tools from Xilinx. IceZUM board is about freedom

## News

* **2016/09/26**: The Icezum Alhambra v1.1 design is sent to [Surtel](http://www.surtel.es) (Located in Jaen, Spain) for manufacturing a batch of 110 boards!. The boards should be ready (pcb + smd mounting) by Nov-11th.

* **2016/09/24**: Talk about Opensource FPGAs at the Madrid Mini maker faire (in spanish). The icezum Alhambra v1.1-RC1 is shown ([More information](https://github.com/Obijuan/myslides/wiki/2016_09_24-Madrid-Maker-faire:FPGAwars-explorando-el-lado-libre)) ([Pictures](https://goo.gl/photos/6FATTo7BATbypyBV9))

* **2016/09/23**: The Icezum Alhambra v1.1-RC1 is shown for the first time in Granada University. Demos are performed during the talk: "FPGAs libres"(in spanish) ([More information](https://github.com/Obijuan/myslides/wiki/2016_09_23-Granada-Geek-FPGAs-Libres)) ([Pictures](https://goo.gl/photos/tQLoQrpZGNPAuqMD9))

* **2016/09/22**: Three Icezum Alhambra V1.1-RC1 are hand mounted and tested. They work ok!  
<img src="https://github.com/FPGAwars/icezum/raw/v1.1-altium/wiki/v1.1-RC1/PCB-Icezum-Alhambra-v1.1-RC1-Three-prototypes-hand-mounted.jpg" width="300px">  
([Large image](https://github.com/FPGAwars/icezum/raw/v1.1-altium/wiki/v1.1-RC1/PCB-Icezum-Alhambra-v1.1-RC1-Three-prototypes-hand-mounted.jpg))
([More images](https://goo.gl/photos/LNhoHUZJssGUk7si8))

* **2016/09/14**: The **10 PCBs** (**V1.1-RC1**) from PCBway has arrived to Pinos del valle (Granada, Spain)!  
 <img src="https://github.com/FPGAwars/icezum/raw/v1.1-altium/wiki/v1.1-RC1/PCB-Icezum-Alhambra-v1.1-RC1-top.jpg" width="300px">  
  ([Large image](https://github.com/FPGAwars/icezum/raw/v1.1-altium/wiki/v1.1-RC1/PCB-Icezum-Alhambra-v1.1-RC1-top.jpg))
  ([More images](https://github.com/FPGAwars/icezum/tree/v1.1-altium/wiki/v1.1-RC1))

* **2016/09/02**: V1.1-RC1 is ready. It is sent to [pcbway](http://www.pcbway.com/) for manufactoring 10 PCBs for testing
* **2016/07/28**: [Icezum V10K is Released!](https://github.com/FPGAwars/icezum/releases/tag/v1.0k) Technological Heritage Edition. This version belongs to our Technological Heritage. Anyone in the world can study this board, modify it and create derived work. The board has been created from the scratch using **only Opensource tools**:
  * PCB, esquematics: Migrated to Kicad (4.0.2)
  * 3D Models: Freecad (0.16)
  * Pinout: Inkscape (0.91)
  * BOM: LibreOffice (5.1.4.2)


* **2016/05/30**: Icezum schematic **migrated to Kicad**! ([Folder](https://github.com/FPGAwars/icezum/tree/master/src-kicad))
  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/icezum-schematic-kicad-screenshot.png" width="300px">  
  ([Large image](https://github.com/FPGAwars/icezum/raw/master/wiki/icezum-schematic-kicad-screenshot.png))

* **2016/05/18**: Icezum pinout **migrated to SVG**, so that anyone can open / edit / modify it using **inkscape** (only opensource tools) ([Repo folder](https://github.com/FPGAwars/icezum/tree/master/doc/pinout))  
  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/icezum-pinout-screenshot-inkscape.png" width="300px">  
  ([Large image](https://github.com/FPGAwars/icezum/raw/master/wiki/icezum-pinout-screenshot-inkscape.png))

* **2016/05/04**: **Alberto Piganti** [has made a wonderful pinout](http://www.pighixxx.com/test/portfolio-items/icezum/) ¡Thanks!
  <img src="https://github.com/FPGAwars/icezum/raw/master/doc/pinout/icezum-pinout.png" width="300px">  
  ([Large image](https://github.com/FPGAwars/icezum/raw/master/doc/pinout/icezum-pinout.png))

* **2016/03/08**: The first 5 prototypes are ready! :-)  
  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/2016-03-04-Mounting-first-prototype/icezum-alhambra-1.jpg" width="300px">  
  ([Large image](https://github.com/FPGAwars/icezum/raw/master/wiki/2016-03-04-Mounting-first-prototype/icezum-alhambra-1.jpg))

* **2016/03/07**: First bitstream downloaded into the IceZUM Alhambra from GNU/Linux Ubuntu 15.10. Using [platformio-fpga](https://github.com/FPGAwars/Platformio-FPGA) and the [Icestorm toolchain](http://www.clifford.at/icestorm/)  
  <img src="https://raw.githubusercontent.com/FPGAwars/icezum/master/wiki/2016-03-04-Mounting-first-prototype/icezum-alhambra-mounting-17-1.jpg" width="300px">

* **2016/03/05**: First bitstream downloaded into the IceZUM Alhambra! The test has been done with the iceprog cross-compiled for windows  
  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/2016-03-04-Mounting-first-prototype/icezum-alhambra-mounting-15.jpg" width="300px">

* **2016/03/04**: [Soldering and initial tests](https://github.com/FPGAwars/icezum/wiki/Mounting-the-first-2-prototypes)  
  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/2016-03-04-Mounting-first-prototype/icezum-alhambra-mounting-12.jpg" width="300px">

* **2016/03/03**: ¡The first PCBs have arrived! :-) ([Image](https://github.com/FPGAwars/icezum/raw/master/wiki/Icezum-Alhambra-pcb-1.jpg))  
  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/Icezum-Alhambra-pcb-1.jpg" width="300px">

* **2016/02/28**: This flavour of icezum will be called **Icezum Alhambra**. The name was suggested by **Sebastián Gallardo** in [this post in the FPGA-war spanish google group](https://groups.google.com/d/msg/fpga-wars-explorando-el-lado-libre/f1W0Vtt5NdE/LEDRSXudGwAJ). The Author (Eladio Delagado) is from a small town in **Granada**, called [Pinos del Valle](https://es.wikipedia.org/wiki/Pinos_del_Valle)
* **2016/02/27**: The **PCBs** have been already **manufactured** by pcbway and they are sending them. The **estimated delivery date** is **March 03 2016**. Can't wait to have then in our hands!

* **2016/02/22**: Components from Farnell has arrived!  
  <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/icezum-rev1-1607-components-3.jpg" width="200px">

* **2016/02/19**: Initial components for mounting the prototypes has arrived! :-)

| Image  | Description
|--------|-----------------
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/icezum-rev1-1607-components-1.jpg" width="200px"> | Lattice ice40HX1K FPGAs
| <img src="https://github.com/FPGAwars/icezum/raw/master/wiki/icezum-rev1-1607-components-2.jpg" width="200px"> | Components in their bags


* **2016/02/18**: PCB Initial version (rev 1.0-1607) is sent for manufactoring. 5 units for testing. Manufacturer: [pcbway](http://www.pcbway.com/)

## History of the project

![](https://github.com/FPGAwars/icezum/raw/master/wiki/Icezum-alhambra-releases-tools-diagram.png)

Icezum Alhambra releases and EDA tools used over time

### V1.0
* **2015-12-20**: The icezum board was conceived in the **BQlabs**, the robotics and innovation department at [BQ](https://www.bq.com/es/). The idea was to have a very easy to use FPGA board, fully openhardware, similar to Arduino/ZUM boards, so that anyone can connect sensors and create robots or small projects using an FPGA instead of a processor. We wanted to extend the educational approach of BQ to the digital circuits design. At that time, Juan Gonzalez (Obijuan) was the head of the department. Eladio Delgado, a very-skilled senior external engineer was assigned the task of designing the board. He was already involve in other projects with BQ

* **2016-02-18**: [The icezum board bqlabs repo](https://github.com/bqlabs/icezum) at github is created and all the V1.0 files released

*  **2016-02-29**: The board was renamed to **Icezum Alhambra** because Eladio lives in a small town in Granada. The name was suggested by **Sebastián Gallardo** in [this post in the FPGAwars community](https://groups.google.com/d/msg/fpga-wars-explorando-el-lado-libre/f1W0Vtt5NdE/LEDRSXudGwAJ) (In Spanish)

* **2016-03-05**: The first prototype is built and a bitstream is successfully upload into the board! [Images](https://github.com/FPGAwars/icezum/raw/master/doc/2016-03-04-Mounting-first-prototype/icezum-alhambra-mounting-15.jpg) 10 PCBs were manufactured in total. 5 Prototypes were mounted (by hand) by Eladio and his sister María. 5 more were mounted one mounth later

* **2016-04-14**: BQlabs was disolved and this proyect was stopped. Many thanks to BQ  for all its help during this period. Thanks for sponsoring the Icezum board


### V1.0K
* **2016-04-20**: The project is continued by the FPGAwars community, lead by Obijuan. The [FPGAwars github organization](https://github.com/FPGAwars)) is created and all the repositories related to openfpgas are moved there

* **2016-05-01**: A Small local crowdfunding is organized in the FPGAwars community ([Original message, in spanish](https://groups.google.com/d/msg/fpga-wars-explorando-el-lado-libre/oLFzYPqCOcQ/OsMxYKnuAQAJ)). Only 100 V1.1 boards will be manufactured if an amount of 6500€ is raised

* **2016/05/18**: After two weeks, we already have the commitment of the people for paying the money for building the boards ([Board funded!](https://groups.google.com/d/msg/fpga-wars-explorando-el-lado-libre/oLFzYPqCOcQ/luBcnXpBBwAJ))

* **2016/05/30**: The icezum Alhambra is being **migrated to Kicad** by Juan Gonzalez (Obijuan). Also the 3D models were designed with FreeCAD, so that the Icezum Alhambra is not only an openhardware board, but also a board **designed with opensource tools**. This way, anyone in the world can easily have access to all the designs, to study them, modify them and creating new boards from them. This version will be called V1.0K (K stands for kicad). It is not going to be manufactured, but rather a starting point for the future versions

* **2016/07/03**: All the money (6500€ in total) is received from the backers! Thanks a lot!!! ([Backers list](https://docs.google.com/spreadsheets/d/1yngU6kfMr5JWJYXrxBMJ7l1Cai2iuucMDoND4NpgU5Y))

* **2016/07/28**: V1.0K is released!

### V1.1

 * **2016/04/20**: In paralell with the V1.0K version, Eladio started to work on the V1.1, which is the one that will be manufactured for the backers. As there were still no Kicad version when Eladio started, It is being designed in Altium and will be migrated later to Kicad as the V1.1K version

 * **2016/09/22**: Three Icezum Alhambra V1.1-RC1 are hand mounted and tested. They work ok!. The PCBs were manufactured in pcbway. The design is validated

 * **2016/010/03**: [Icezum Alhambra v1.1-RC1 is released](https://github.com/FPGAwars/icezum/releases/tag/v1.1-RC1)

### V1.1K

 TODO


## Authors
* **V1.0**: Eladio Delgado Mingorance, from Pinos del Valle, Granada, Spain. Sponsored by [BQ](https://www.bq.com/es/)
* **V1.0K**: Migrated to Kicad by Juan González (Obijuan). 3D models designed with FreeCAD. Everything is generated using only opensource tools (schematics, pcb, 3D models, pinout, BOM...). This version belongs to our T**echnological Heritage**
* **V1.1**: Eladio Delgado Mingorance, from Pinos del Valle, Granada, Spain

## Credits
* [BQ](https://www.bq.com/es/). Thanks for funding this project from 2015-12-20 to 2016-04-14. During this period, the icezum V1.0 was born and 10 prototypes were manufactured.
* María Delgado Mingorance, for helping in the manufacturing and design of the V1.0
* V1.0 was derived from the [Arduino Uno board](https://www.arduino.cc/en/Main/ArduinoBoardUno)
* V1.0 was derived from the [zum core board](https://github.com/bq/zum/tree/master/zum-core) by BQ
* V1.0 was derived from the [Icestick](http://www.latticesemi.com/icestick) by Lattice
* V1.0K was derived from Icezum Alhambra V1.0 by BQ
* V1.1 was derived from Icezum Alhambra V1.0 by BQ
* [Icestorm project](http://www.clifford.at/icestorm/), by Clifford Wolf and Mathias Lasser
* Icezum Pinout, by [Alberto Piganti](http://www.pighixxx.com/test/2016/05/icezum-pinout/)
* [Jairo Zerberos](https://github.com/zerberros). Migration of the FT2232H schematic symbol from altium to kicad. Thanks!
* [altium2kicad](https://github.com/thesourcerer8/altium2kicad]). Tool used for the migration from Altium to Kicad. Many thanks to the developers!
* [Kicadstepup](https://sourceforge.net/projects/kicadstepup/). Tool for exporting the board to FreeCAD
* Juan González (Obijuan): V1.0 specifications. Migration to Kicad (V1.0K)
* [Alhambra festival picture](http://beentheredrawnthat.blogspot.com.es/2016/07/festivales-de-musica-y-danza-alhambra.html), by Cristina Urdiales. Thanks for this beautiful paiting!

## Acknowledges
* Many thanks to [BQ](https://www.bq.com/es/), for funding the initial prototype V1.0, during the period 2015-12-20 to 2016-04-14. Thanks a lot for increasing our technological heritage by sponsoring openhardware boards.

![](https://github.com/FPGAwars/icezum/raw/master/wiki/bq-logo.png)

## License

![](https://github.com/FPGAwars/icezum/raw/master/wiki/attribution-share-alike-creative-commons-license.png)

Licensed under [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/)
