# FireAnt Quick Start Guide

## Table of Content
* [Introduction to FireAnt](#introduction-to-fireant)
* [Features and Specification](#features-and-specification)
* [Pinout Diagram](#pinout-diagram)
* [Getting Start](#getting-start)
  * [Downloading and Installing Efinity Software](#downloading-and-installing-efinity-software)
  * [Connecting the FireAnt](#connecting-the-fireant)
  * [Programming Device](#programming-device)
* [Create your own Project](#create-your-own-project)
  * [Efinity Software Graphical Interface (GUI)](#efinity-software-graphical-interface-gui)
  * [Creating New Project](#creating-new-project)
  * [Creating New Design File (Verilog)](#creating-new-design-verilog)
  * [Declaring Peripheral](#declaring-peripheral)
    * [GPIO and GPIO Bus](#gpio-and-gpio-bus)
    * [Internal Oscillator](#internal-oscillator)
    * [Phase Locked Loop (PLL)](#phase-locked-loop-(pll))
  * [Automated Flow to Generate Bitstream](#automated-flow-to-generate-bitstream)
  * [Using Efinity Programmer](#using-efinity-programmer)
* [Resource](#resource)
* [Activity Log](#activity-log)

---
 
## Introduction to FireAnt
   
## Features and Specification

* Efinix Trion T8 FPGA
  * 7384 LE Counts
  * 8 Embedded Multipliers
  * 1 Low Power Oscillator
  * 1 PLL
  * 122.88 kbit Internal RAM
  * Package Size: BGA-81 5x5mm
* Dimension: 51.4 x 18.3 mm
* Supply Voltage: VBUS 5V | VCC 3.3V
* VCCIO: 3.3V
* Onboard 33.333MHz Crystal Oscillator for PLL
* 35 GPIOs
* 6 LED (Incl 4 User-configurable LED)
* Flash: 8 Mbit Serial NOR Flash

* Programming Interface:
  * USB 2.0 Hi-Speed(480Mb/s)
  * JTAG _(with exposed pin in bottom layer via external JTAG programmer)_
* Development Platform: Efinity Software (xx Licensed)
* 

### Pinout Diagram

<img src="https://github.com/tommy-leung/FireAnt/blob/master/img/wiki/FireAnt_PinoutDiagram.png" width="500">

## Getting Start

### Downloading and Installing Efinity Software
See [Installation Guide](wiki/Efinity-Software-Installation-Guide) for detail. 

### Connecting the FireAnt
Connect the FireAnt to PC using micro-USB cable. Open ***Efinity Programmer*** and make sure the USB Target is correct in ***Configuration***. You should be able to see the device name in ***USB Target*** (_Single RS232-HS_). If not, try clicking refresh button on the right hand side.
![programming-device-step1-1](https://github.com/tommy-leung/FireAnt/raw/master/img/wiki/zadig-installation-step6.JPG)

### Programming Device
Download [blinky.hex](https://github.com/tommy-leung/FireAnt/blob/master/examples/blinky/outflow/blinky.hex) as an example. Click on ***Select Image File*** button [[https://github.com/tommy-leung/FireAnt/blob/master/img/wiki/efinity-programmer-select-image-file.JPG|alt=efinity-programmer-select-image-file]] next to ***Image*** text box. 

![programming-device-step1-1](https://github.com/tommy-leung/FireAnt/blob/master/img/wiki/programming-device-step1-1.JPG)

Then choose _blinky.hex_ in your download directory and tap on ***Start Program*** button.

![programming-device-step1-2](https://github.com/tommy-leung/FireAnt/blob/master/img/wiki/programming-device-step1-2.JPG)

When the programming process complete. The FireAnt should reset and reload the freshly downloaded image automatically as shown below.

![blinky](https://github.com/tommy-leung/FireAnt/blob/master/img/wiki/blinky.gif)

You are now able to download custom bitstream onto your FireAnt. Project *blinky* can be found in [Resource](#resource) below for your reference.

## Create your own Project
It's time to try creating your own project. In this example, we will create the out-of-box demo project (which is a binary counter) from scratch. Firstly, start Efinity Software.

### Creating New Project


![programming-device-step1-2](https://github.com/tommy-leung/FireAnt/blob/master/img/wiki/creating-new-project-step1-1.JPG)

![programming-device-step1-2](https://github.com/tommy-leung/FireAnt/blob/master/img/wiki/creating-new-project-step1-2.JPG)

### Creating New Design File (Verilog)

### Declaring Peripheral

#### Using Existing XML File
We've prepared a XML file to declare necessary GPIO and peripherals for FireAnt. Download _FireAnt.peri.xml_ in [Resource](#resource) below. To use the _FireAnt.peri.xml_, simply copy the file to the project folder. (i.e. _$EFINITY_HOME/project/<custom_project>/_). Efinity Software will read and modify the XML file for the project when Efinity Interface Designer started from graphical interface of IDE.

**Noted that specifying redundant peripheral/GPIOs will cause synthesis failure. You need to manually erase  those not needed.** You can also create these peripheral for your own purpose. See below for detail instructions.

#### GPIO and GPIO Bus







#### Internal Oscillator


#### Phase Locked Loop (PLL)








### Automated Flow to Generate Bitstream

### Using Efinity Programmer

## Resource
_Examples in compressed folder below consist of both source code and hex bitstream._

- [FireAnt.peri.xml]() - FireAnt Peripheral used in Efinity Interface Designer. See [Declaring Peripheral](#declaring-peripheral) for instruction.
- [OOB_DEMO.zip]() - The Out-Of-Box Demonstration.
- [blinky.zip](https://github.com/tommy-leung/FireAnt/blob/master/examples/blinky.zip) - Project source for the [Programming Device](#programming-device) example.
- [counter.zip]() - Project source for the [Create your own Project](#create-your-own-project) example. 


## Activity Log
