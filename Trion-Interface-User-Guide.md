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
* [Simple PLL Clock](#simple-pll-clock)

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

### GPIO Bus


## Oscillator Block
### Oscillator
FireAnt has 1 low-frequency oscillator tailored for low-power operation. The oscillator runs at nominal frequency of 10 kHz. Designers can use the oscillator to perform always-on functions with the lowest power possible. Its output clock is available to the GCLK network.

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


## Simple PLL Clock
** About the Simple PLL Interface
The T4/T8 has 1 PLL to synthesize clock frequencies. The PLL's reference clock input comes from a dedicated GPIO's alternate input pin. The PLL consists of a pre-divider counter (N counter), a feedback multiplier counter (M counter), post-divider counter (O counter), and an output divider per clock output.

The counter settings define the PLL output frequency:
   FPFD = FIN / N
   FVCO = FPFD x M
   FOUT = FVCO / (O x Output divider)
where:
- FVCO is the voltage control oscillator frequency
- FOUT is the output clock frequency
- FIN is the reference clock frequency
- FPFD is the phase frequency detector input frequency

> Note: The reference clock must be between 10 and 50 MHz.
> The PFD input must be between 10 and 50 MHz.
> The VCO frequency must be between 500 and 1,500 MHz.

1 Add a GPIO block.
2 Enter the instance name.
3 Choose input as the mode.
4 Choose alternate as the connection type.
5 In the Resource Assigner, assign it to the resource shown in the summary.
- Specify general settings such as the PLL resource, reset pin name, and locked pin name.
- Under VCO Frequency, specify the reference clock frequency, multiplier, and predivider. The software calculates and displays the resulting VCO frequency. If the VCO is
outside of the allowed range, it displays in red.
- Under PLL Frequency, choose the post divider. The software calculates and displays the
PLL frequency.
- The simple PLL has three output clocks. Enable the output clocks you want to use,
and specify the clock name and output divider. The software calculates and displays the
resulting output frequency.

