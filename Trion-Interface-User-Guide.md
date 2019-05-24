## Table of Content
* [GPIO Interface](#gpio-interface)
  * [GPIO Block](#gpio-block)
  * [GPIO Bus Block](#gpio-bus-block)
  * [Resource Assigner Table](#resource-assigner-table)
* [Oscillator Block](#oscillator-block)
* [Simple PLL Clock](#simple-pll-clock)

## GPIO Interface

### GPIO Block
GPIO block defines the functionality of the GPIO pins. The mode selected determines the GPIO capabilities and configuration. There are five GPIO modes which are _input_, _output_, _inout_, _clkout_ and _none_.

#### Step 1
To create new GPIO block, right click on _GPIO_ in the Designer Explorer and then click _Create Block_.

![creating-gpio-block-step1-1](https://github.com/tommy-leung/FireAnt/raw/master/img/wiki/creating-gpio-block-step1-1.JPG)

#### Step 2
Specify the instance name


T4/T8 FPGAs have simple I/O interface with logic and a buffer. The GPIO support the 3.3 V LVTTL and 1.8 V, 2.5 V, and 3.3 V LVCMOS I/O standards. The GPIOs are grouped into banks. Each bank has its own VCCIO that sets the bank voltage
for the I/O standard. Each GPIO consists of I/O logic and an I/O buffer. I/O logic connects the core logic to the I/O buffers. I/O buffers are located at the periphery of the device.

The I/O logic comprises three blocks:
- Input register—Capture interface signals from the I/O before being transferred to the core logic
- Output register—Register signals from the core logic before being transferred to the I/O buffers
- Output enable register—Enable and disable the I/O buffers when I/O used as output

The Trion I/O buffer supports weak pull-up mode, weak pull-down mode, and the input I/O buffer supports a Schmitt trigger mode. The output I/O buffer has four settings for programmable drive strength as well as an option to enable or disable the slew rate. Turn on the Enable Slew Rate option in the Efinity® Interface Designer for a slow slew rate; turn the option off for a fast slew rate. When the I/O buffer is disabled, the output value is tristated. By default, unused GPIO pins are tristated and configured in weak pull-up mode.

## Oscillator Block
** Oscillator
The T4/T8 has 1 low-frequency oscillator tailored for low-power operation. The oscillator runs at nominal frequency of 10 kHz. Designers can use the oscillator to perform always-on functions with the lowest power possible. Its output clock is available to the GCLK network.

** Using the Oscillator Block

To use the oscillator, specify the instance name. Choose the resource and the clock pin name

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

