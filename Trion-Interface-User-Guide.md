* GPIO Interface

* Oscillator Block
** Oscillator
The T4/T8 has 1 low-frequency oscillator tailored for low-power operation. The oscillator runs at nominal frequency of 10 kHz. Designers can use the oscillator to perform always-on functions with the lowest power possible. Its output clock is available to the GCLK network.

** Using the Oscillator Block

To use the oscillator, specify the instance name. Choose the resource and the clock pin name

* Simple PLL Clock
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

