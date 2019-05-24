## Table of Content
* [GPIO Interface](#gpio-interface)
  * [GPIO Block](#gpio-block)
    * [Input Mode](#input-mode)
    * [Output Mode](#output-mode)
    * [Inout Mode](#inout-mode)
    * [Clock Output Mode](#clock-output-mode)
    * [None](#none)
  * [GPIO Bus Block](#gpio-bus-block)
* [Oscillator Block](#oscillator-block)
  * [About Oscillator](#about-oscillator)
  * [Using the Oscillator Block](#using-the-oscillator-block)
* [Simple PLL Clock](#simple-pll-clock)
  * [About the Simple PLL Inteface](#about-the-simple-pll-interface)
  * [PLL Pins](#pll-pins)
  * [PLL Settings](#pll-settings)
  * [Using Simple PLL clock](#using-simple-pll-clock)

## GPIO Interface
Trion T8 FPGAs have simple I/O interface with logic and a buffer. The GPIOs support the 3.3V LVTTL and 1.8V, 2.5V, 3.3V LVCMOS I/O standards. These GPIOs are grouped into banks with separate bank voltage V<sub>CCIO</sub> for different I/O standards. For simplicity, FireAnt has bonded all banks to 3.3V. Each GPIO consists of I/O logic and I/O buffer. I/O logic connects the core logic to the I/O buffers. I/O buffers are located at the periphery of the device.

### GPIO Block
GPIO block defines the functionality of the GPIO pins. The mode selected determines the GPIO capabilities and configuration. 

#### Step 1
To create new GPIO block, right click on _GPIO_ in the Designer Explorer and then click _Create Block_.

![creating-gpio-block-step1-1](https://github.com/tommy-leung/FireAnt/raw/master/img/wiki/creating-gpio-block-step1-1.JPG)

#### Step 2
Specify the instance name, then ***PRESS ENTER*** to activate (you can validate the changes on _Block Summary_ next to _Block Editor_ before and after pressing ENTER. Next open _Resource Assigner_ to assign a resource for the signal.

![creating-gpio-block-step2-1](https://github.com/tommy-leung/FireAnt/raw/master/img/wiki/creating-gpio-block-step2-1.JPG)

The _Resource Assigner_ provides a table view of all GPIO resources in your chosen FPGA and information about them, such as whether they are used, the I/O bank, pad, and package pin, and the instance assigned to the resource.

To assign a resource:

1. Select an unused resource.
2. Click _Assign Resource_ Button

> Note: If the block you selected has a resource assigned, the software highlights it in the table. Before you can assign a new resource, click Clear Assigned Resource to remove the setting.

![creating-gpio-block-step2-2](https://github.com/tommy-leung/FireAnt/raw/master/img/wiki/creating-gpio-block-step2-2.JPG)

#### Step 3
Next define the GPIO modes. There are five GPIO modes which are _input_, _output_, _inout_, _clkout_ and _none_:

##### _Input_ Mode
Use _Input_ mode for input signals.

* ***Pin Name***: The _Pin Name_ must match the top level RTL design.
* ***Connection Type***: Indicate whether you want to use the normal or alternate pin function. (This option only applies to pins that have alternate functions. Refer to the data sheet for your FPGA for pin information.) For example, FireAnt uses GPIOL_20 as PLL reference clock input. In this case, set the connection type to alternative when specifying your PLL instance.
* ***Register Option***: Choose whether the input is registered. If you enable the register option, you must also define the input clock.
* ***Pull Option***: Choose a weak pullup, pulldown, or none.
* ***Enable Schmitt Trigger***: Optionally enable a Schmitt trigger.

##### _Output_ Mode
Use _output_ mode for output signals.

* ***Pin Name***: The _Pin Name_ must match the top level RTL design.
* ***Constant Output***: Choose "**1**" for V<sub>CC</sub> or "**0**" for GND. Otherwise, leave this option as none.
* ***Register Option***: Choose whether the output is registered or has an inverted register. If you enable the register option, you must also define an output clock.
* ***Drive Strength***: Choose the drive strength.

| Drive Strength | I<sub>OH</sub> (mA) | I<sub>OL</sub> (mA) |
| :---: | :---: | :---: |
| 1 | 14.4 | 8.0 |
| 2 | 19.1 | 10.5 |
| 3 | 23.9 | 13.3 |
| 4 | 28.7 | 15.8 |

Junction Temperature T<sub>J</sub> = 25 <sup>o</sup>C, V<sub>CCIO</sub> = 3.3V, power supply at nominal voltage.

* ***Enable Slew Rate***: Optionally enable slew rate.

##### _Inout_ Mode
Use _inout_ mode for bidirectional signals.

* Input / Output: Inout mode has the same options for the input and output as the input and output modes.
* Output Enable: Inout mode also has an output enable signal (optionally registered) to enable or disable the output buffer
  * ***Pin Name***: The _Pin Name_ must match the top level RTL design. Setting the output enable signal to high “***1***” in your RTL design enables the output buffer.
  * ***Register Option***: Choose whether the _Output Enable_ signal is registered. If you enable the register option, you must also define an output clock.

##### _Clock Output_ Mode
Use _clkout_ mode for clock output signals. You do not need to name the pin, but you do need to choose the clock to be an output.

##### _None_
Use _none_ for unused signals. Specify whether the unused signal should have a weak pullup (default) or pulldown.

> Remember to _Check Design_ and _Generate Efinity Constraint File_ every time you change settings in Efinity Interface Designer.


### GPIO Bus
The GPIO bus is an easy way to add a group of GPIO blocks and make settings for the signal group.

#### Step 1
To create a GPIO Bus, right click on _GPIO_ in the Designer Explorer and then click _Create GPIO Bus_.

![creating-gpio-bus-step1-1](https://github.com/tommy-leung/FireAnt/raw/master/img/wiki/creating-gpio-bus-step1-1.JPG)

#### Step 2
Specify a bus _Name_, the bus _Width_, and the _Mode_ (input, output, or inout) and click _Next_.
![creating-gpio-bus-step2-1](https://github.com/tommy-leung/FireAnt/raw/master/img/wiki/creating-gpio-bus-step2-1.JPG)

#### Step 3
The wizard displays options for _Input_, _Output_, or _Inout_, depending on the mode you selected. Refer to the [GPIO Block](#gpio-block) for a description of these options. Make your selections and click _Next_.

![creating-gpio-bus-step3-1](https://github.com/tommy-leung/FireAnt/raw/master/img/wiki/creating-gpio-bus-step3-1.JPG)

![creating-gpio-bus-step3-2](https://github.com/tommy-leung/FireAnt/raw/master/img/wiki/creating-gpio-bus-step3-2.JPG)

![creating-gpio-bus-step3-3](https://github.com/tommy-leung/FireAnt/raw/master/img/wiki/creating-gpio-bus-step3-3.JPG)

#### Step 4
Review the bus properties and click _Finish_. The software adds the new bus under GPIO.

![creating-gpio-bus-step4-1](https://github.com/tommy-leung/FireAnt/raw/master/img/wiki/creating-gpio-bus-step4-1.JPG)

#### Step 5
After you create a bus, you can make additional settings for each signal.

1. Expand **GPIO** > **&lt;bus name>**.
2. Make any block-specific settings in the _Block Editor_.
3. Assign a resource for the signal using the _Resource Assigner_.

> Remember to _Check Design_ and _Generate Efinity Constraint File_ every time you change settings in Efinity Interface Designer.


## Oscillator Block
### About Oscillator
FireAnt has one low-frequency oscillator tailored for low-power operation. The oscillator runs at nominal frequency of 10 kHz. Designers can use the oscillator to perform always-on functions with the lowest power possible. Its output clock is available to the GCLK network.

### Using the Oscillator Block

#### Step 1
To use the oscillator, right click on _Oscillator_ in the Designer Explorer and then click _Create Block_.

![creating-oscillator-block-step1-1](https://github.com/tommy-leung/FireAnt/raw/master/img/wiki/creating-oscillator-block-step1-1.JPG)

#### Step 2
Specify the property in _Block Editor_:

* ***Instance Name***: Any name.
* ***Oscillator Resource***: Only _OSC_0_ is available for FireAnt (Trion T8).
* ***Pin Name***: The _Pin Name_ must match the top level RTL design.

![creating-oscillator-block-step2-1](https://github.com/tommy-leung/FireAnt/raw/master/img/wiki/creating-oscillator-block-step2-1.JPG)

> Remember to _Check Design_ and _Generate Efinity Constraint File_ every time you change settings in Efinity Interface Designer.


## Simple PLL Clock
### About the Simple PLL Interface 
Trion T8 has one Simple PLL to synthesize clock frequencies. The PLL's reference clock input comes from a dedicated GPIO's alternate input pin (FireAnt: GPIOL_20). The PLL consists of a pre-divider counter (N counter), a feedback multiplier counter (M counter), post-divider counter (O counter), and an output divider per clock output.

The counter settings defined the PLL output frequency:

F<sub>PFD</sub> = F<sub>IN</sub> / N

F<sub>VCO</sub> = F<sub>PFD</sub> x M

F<sub>OUT</sub> = F<sub>VCO</sub> / (O x Output divider)

where:
- F<sub>VCO</sub> is the voltage control oscillator frequency
- F<sub>OUT</sub> is the output clock frequency
- F<sub>IN</sub> is the reference clock frequency
- F<sub>PFD</sub> is the phase frequency detector input frequency

> Note: 
> - The reference clock F<sub>IN</sub> must be between 10 and 50 MHz.
> - The F<sub>PFD</sub> input must be between 10 and 50 MHz.
> - The F<sub>VCO</sub> frequency must be between 500 and 1,500 MHz.

### PLL Pins
| Port | Direction | Description |
| --- | :---: | --- |
| CLKIN | Input | Reference clock. This port is also a GPIO pin; the GPIO pins' alternate function is configured as a reference clock. |
| RSTN | Input | Active-low PLL reset signal. When asserted, this signal resets the PLL; when de-asserted, it enables the PLL. Connect this signal in your design to power up or reset the PLL. Assert the RSTN pin for a minimum pulse of 10 ns to reset the PLL. |
| CLKOUT0 / CLKOUT1 / CLKOUT2 | Output | PLL output. The designer can route these signals as input clocks to the core's GCLK network. |
| LOCKED | Output | Goes high when PLL achieves lock; goes low when a loss of lock is detected. Connect this signal in your design to monitor the lock status. This signal is analog asynchronous. |

### PLL Settings
| Setting | Allowed Values | Notes |
| --- | --- | --- |
| N counter | 1-15 (integer) | Pre-divider |
| M counter | 1-255 (integer) | Multiplier |
| O counter | 1, 2, 4, 8 | Post-divider |
| Output divider | 2, 4, 8, 16, 32, 64, 128, 256 | Output divider (independent clock output) |

### Using Simple PLL Clock
We set 50 MHz clock output with 33.33MHz reference clock in as example below: 

#### Step 1
To use the Simple PLL clock, right click on _PLL_ in the Designer Explorer and then click _Create Block_.

![creating-pll-block-step1-1](https://github.com/tommy-leung/FireAnt/raw/master/img/wiki/creating-pll-block-step1-1.JPG)

#### Step 2
Specify the property in _Block Editor_ as below:

| Property | Value | Notes |
| --- | --- | --- |
| Instance Name | PLL_INST_1 | Any name |
| PLL Resource | PLL_0 | Only one option |
| Reset Pin Name | PLL_RSTN | The _Reset Pin Name_ must match the top level RTL design |
| Locked Pin Name | PLL_LOCKED | The _Locked Pin Name_ must match the top level RTL design |
| Reference Clock Frequency (MHz) | 33.33 |  |
| Multiplier (M) | 24 |  |
| Pre Divider (N) | 1 |  |
| Post Divider (D) | 1 |  |
| Enable Output Clock 0 | Checked |  |
| Output Clock 0 Pin Name | PLL_CLKOUT | The _Output Clock 0 Pin Name_ must match the top level RTL design |
| Output Clock 0 Output Divider | 16 |  |
| Enable Output Clock 1 | Un-checked |  |
| Enable Output Clock 2 | Un-checked |  |

![creating-pll-block-step2-1](https://github.com/tommy-leung/FireAnt/raw/master/img/wiki/creating-pll-block-step2-1.JPG)

#### Step 3
Create a GPIO block and assign **GPIOL_20** to the block, config the settings as below:
- Instance Name: PLL_INST_1_CLKIN (or any name)
- Mode: Input 
- Pin Name: PLL_INST_1_CLKIN
- Connection Type: alternative

For instruction to create a GPIO Block. Refer to [GPIO Block](#gpio-block).

![creating-pll-block-step3-1](https://github.com/tommy-leung/FireAnt/raw/master/img/wiki/creating-pll-block-step3-1.JPG)

> Remember to _Check Design_ and _Generate Efinity Constraint File_ every time you change settings in Efinity Interface Designer.