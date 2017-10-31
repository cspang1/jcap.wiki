<h1>Video Part 2</h1>
<br>
<p align="center"><img src="http://s13.postimg.org/gvpwb1rbb/VGA_signal_format.gif" alt="VGA Waveform"></p>

<h2>VGA Video Generation</h2>

<p>The first video mode to be developed is VGA, due to the wide availability and accessibility of VGA monitors for testing and verification. The question has arisen as to why I don't just re-purpose or reuse existing video drivers, and the answer is two-fold:
<ul>
<li>I want to be able to tailor the graphics driver from scratch as directly as possible for retro arcade games, and</li>
<li>It's a good learning experience in the fields of graphics development and assembly programming</li>
</ul>
Some more detailed information on VGA timing is necessary to produce the signals programatically.
</p>

<h3>VGA Timings</h3>

<p>Probably the most vanilla and straight-forward video mode to generate is the standard 640x480 @ 60 Hz. Down the road, more esoteric resolutions such as the classic 224x288 can be extrapolated from this "baseline":</p>

<table>
<caption>VGA Signal Timing</caption>
    <tr>
       <th>Resolution</th>
         <td>640 x 480</td>
    </tr>
    <tr>
       <th>Horizontal Frequency</th>
          <td>31.46875 kHz</td>
    </tr>
    <tr>
       <th>Vertical Frequency</th>
          <td>60 Hz</td>
    </tr>
    <tr>
       <th>Pixel Clock Frequency</th>
          <td>25.175 MHz</td>
    </tr>
</table>

<p>The most piece of important to take away from this table is the pixel clock frequency. This value tells us exactly the rate at which the bits have to be banged out of the microcontroller. Once this pixel rate has been established, the timings for the active video, sync pulses, and all the porches in-between can be generated. But how?</p>

<h2>The Propeller Video Generator</h3>

<h3>Why is it necessary?</h2>

<p>Let's assume an unpleasant scenario where we have to manually toggle the various VGA signals, pin-by-pin. Toggle for Hsync, toggle for VSync, toggle to change between all 64 possible 6-bit RGB color combinations (right now we're working with an 8-bit VGA signal from the Propeller, meaning 6 bits for color in the form of RRGGBB and 2 sync signals for HSync and VSync giving RRGGBBHV)... doesn't sound appealing. As a matter of fact, for most practical cases it's not even possible! Consider the absolute <i>maximum</i> rate at which you can even toggle a pin using the <b>mov</b> instruction: 1 second/(CLK_FREQ/CLK_PER_INSTR/2). For an 80 MHz clock, and at 4 clock cycles per instruction, this would mean the smallest period of a pulse would be 100 ns. That's 10 MHz at BEST; not even half the bandwidth we need to generate our 25.175 MHz VGA signal.</p>

<h3>What does it do?</h2>

<p>The Video Generator remedies this shortfall by using a phased-lock-loop (PLL) in combination with a counter module to output data at a rate greater than the base clock speed limited by instruction time (toggles are done in hardware, without the constraints of <i>n</i> clock-cycle instruction execution time). The base clock provides the input for the Counter A module, which is configured to use a PLL in combination with a specific frequency to increment (and therefore cause the LSB to toggle each time, creating a clock signal) at a rate between 500 kHz and 128 MHz. This new clock signal is then used by the Video Generator module to generate video data. The two most important numbers needed to set-up the counter and PLL are the frequency you're starting with and the frequency you're ending with:</p>
<table>
<caption>Key Frequencies</caption>
    <tr>
       <th>Base Clock Frequency</th>
          <td>80 MHz</td>
    </tr>
    <tr>
       <th>Target Pixel Clock Frequency</th>
         <td>25.175 MHz</td>
    </tr>
</table>

<h3>How does it do it?</h3>

<p>Both Counter A (and by extension its PLL) and the Video Generator have control registers which they use to define their behavior. There are several fields within these registers, however most are extremely straightforward and can be understood easily from the Propeller documentation. Only the more complex aspects of setting up the counter and generator are described here.</p>

<h4>Counter A and the PLL</h4>

***

<p>The first thing to configure is the PLL mode of Counter A. The PLL mode works by adding a user-defined frequency in the <b>frqa</b> register to the current value in a 32-bit accumulation register, <b>phsa</b> (such that <b>phsa = phsa + frqa</b>). The MSB of this register is used as the input for the PLL itself, so the rate at which the PLL input is toggled (aka the rate that the MSB of <b>phsa</b> is toggled) is dependent upon the size of the value in <b>frqa</b> (higher values will result in a faster-toggling PLL input, and vice-versa), and the <b>phsa</b> register rolls back to zero on overflow.</p>

<p align="center">
<br>
<img src="https://i.imgur.com/9VE5vJf.png?1" alt="Counter A PLL Mode Block Diagram">
<br>
<p align="center"><b>Counter A PLL Mode Block Diagram</b></p>
</p>

<p>For example, with a base clock rate of 80 MHz and the value 2147483648 (10000000000000000000000000000000) loaded into <b>frqa</b>, the input to the PLL will be a 40 MHz clock signal (each positive edge of the 80 MHz clock will add the <b>frqa</b> value to the <b>phsa</b> register, resulting in the <b>phsa</b> value switching between 2147483648 and rolling over to 0, making the MSB of the register toggle between 1 and 0). This illustrates banally how the <b>frqa</b> and <b>phsa</b> registers work together to create an input for the PLL, but this example PLL input clock rate of 40 MHz isn't actually usable by the PLL. In fact, the PLL will only work with an input clock rate between 4 MHz and 8 MHz due to PLL hardware constraints. But that's ok, because the PLL does the rest of the magic to produce our high clock rates.</p>

<p>To complete the modulation of the clock signal, the PLL itself takes this input and does two things to create the final output: multiplies it by 16, and then multiplies it by one of the following divisions: </p>

<table>
<caption>PLL Input Divisions</caption>
    <tr>
          <td>rate ÷ 128</td>
          <td>rate ÷ 64</td>
          <td>rate ÷ 32</td>
          <td>rate ÷ 16</td>
          <td>rate ÷ 8</td>
          <td>rate ÷ 4</td>
          <td>rate ÷ 2</td>
          <td>rate ÷ 1</td>
    </tr>
</table>

We can see how the min and max output ranges of the PLL are calculated from this schema:

<table>
<caption>PLL Output Range</caption>
    <tr>
       <th>Min</th>
          <td>4 MHz (minimum PLL input clock rate) * 16 * (1/128) = <b>500 KHz</b></td>
    </tr>
    <tr>
       <th>Max</th>
         <td>8 MHz (maximum PLL input clock rate) * 16 * (1/1) = <b>128 MHz</b></td>
    </tr>
</table>

<p>The multiplication by 16 acts as the main clock rate "amplifier", and the various divisions give the user finer control over the final PLL output.</p>

<p>At this point we have all the information we need to configure the Counter A module to convert our 80 MHz base clock signal into our 25.175 MHz pixel clock signal to be used by the video generator. We simply need to determine what value to put into <b>frqa</b> and what divider to use for the PLL. Based on the min and max PLL inputs and possible dividers, choosing the right divider is a simple matter of calculating the min and max possible PLL outputs with each and finding the one our target PLL output falls into:</p>

<table>
<caption>Ranges of PLL Outputs per Divider</caption>
    <tr>
          <th>Dividers:</th>
          <th>1 ÷ 128</th>
          <th>1 ÷ 64</th>
          <th>1 ÷ 32</th>
          <th>1 ÷ 16</th>
          <th>1 ÷ 8</th>
          <th>1 ÷ 4</th>
          <th>1 ÷ 2</th>
          <th>1 ÷ 1</th>
    </tr>
    <tr>
         <th>8 MHz (maximum PLL input)</th>
         <td>1 MHz</td>
         <td>2 MHz</td>
         <td>4 MHz</td>
         <td>8 MHz</td>
         <td>16 MHz</td>
         <td>32 MHz</td>
         <td>64 MHz</td>
         <td>128 MHz</td>
    </tr>
    <tr>
         <th>4 MHz (minimum PLL input)</th>
         <td>500 KHz</td>
         <td>1 MHz</td>
         <td>2 MHz</td>
         <td>4 MHz</td>
         <td>8 MHz</td>
         <td>16 MHz</td>
         <td>32 MHz</td>
         <td>64 MHz</td>
    </tr>
</table>

<p>Our target clock rate of 25.175 MHz falls within the 1÷4 divider range, so we will use that as our divider. Finally,
 simple arithmetic is used to calculate the value to put into <b>frqa</b>:</p>

* PLLOUT = PLLIN * 16 * PLLDIV
* PLLIN = (FRQA * CLKFRQ)/(2^32) [remember: the MSB, or the 32nd bit, of PHSA is the one that is ingested by the PLL]
* ∴ PLLOUT = 16 * PLLDIV * [(FRQA * CLKFRQ)/(2^32)]

<p>Solving for <b>frqa</b>, we get:</p>

* <b>FRQA = (2^28 * PLLOUT)/(PLLDIV * CLKFREQ)</b>

<p>And if:</p>

* <b>PLLOUT = 25,175,000 (25.175 MHz)</b>
* <b>PLLDIV = 1 ÷ 4 (referencing from table)</b>
* <b>CLKFREQ = 80,000,000 (80 MHz)</b>

<p>Then:</p>

* <b>FRQA = (2^28 * 25,175,000)/[(1/4) * 80,000,000]</b>
* ∴ <b>FRQA = 337,893,130</b>

<p>Therefore, by starting the Counter A module in PLL mode via the <b>ctra</b> control register, and setting the <b>frqa</b> register to <b>337,893,130</b>, our Counter A module will run with an output of 25.175 MHz for use by the Video Generator. It may seem like an excessive number of indirect steps to get from A to B here, but it's a powerful paradigm that allows for precision. </p>

<h4>The Video Generator</h4>

***

<p>With the Counter A module properly set-up, configuration of the Video Generator can be performed. Two registers are necessary for producing a VGA signal with the generator: <b>vcfg</b> (the video generator control register) and <b>vscl</b> (the video scale register). The control register serves the same purpose for the generator as <b>ctra</b> does for the counter; setting it up in the correct mode for our uses. In the case of the generator control register, this means: 

* setting the mode to VGA,
* specifying the color depth (1 bit per pixel for 2-color mode or 2 bits per pixel for 4-color mode), and
* specifying which GPIO pins to output the 8-bit signal on. 

It also has fields for TV video signal attributes, which are "don't cares" for VGA mode.</p>

<p>The <b>vscl</b> register is used to set the pixel and frame output rates for the generator. To understand what this means, you have to understand the final critical element of the Video Generator: the <b>waitvid</b> instruction. This instruction is how we actually send data to the generator to be outputted to our screen, and takes two arguments: 

* a long containing the address of a 32-bit color palette (4 8-bit colors for 4-color mode, or the lower two bytes contain 2 8-bit colors for 2-color mode)</p>
* a long containing the address of a 32-bit pixel pattern (16 2-bit pixels, or 32 1-bit pixels)

Each 1 or 2-bit pixel in the pixel pattern indexes the color palette, with 0 being the lowest byte. For example, given a color palette containing <b>red_green_blue_black</b>, a 2-bit pixel of <b>01</b> in the pixel pattern would reference blue in 4-color mode. In 2-color mode, the red and green color bytes wouldn't be accessible (1-bit pixels can only be 1 or 0; blue or black in our example). The <b>waitvid</b> instruction sends the color palette and pixel pattern to the Video Generator which takes each 1 or 2-bit pixel in the pixel pattern starting with the LSB, determines which color it references in the color palette, and outputs that color on the GPIO pins. This means you could change what colors are printed to the screen by changing the color palette, or change which pixels are printed to the screen by changing the pixel pattern. So how does the <b>vscl</b> register fit in?</p>

<p><b>vscl</b> tells the Video Generator what rate to print the pixels at, and how many to print. But wait, didn't we just set the Counter A module up to GIVE the generator the pixel clock to us? And didn't we just learn that the <b>waitvid</b>
 instruction prints out specifically either 16 or 32 pixels depending on the color mode? Absolutely! But being able to change the video scale register on the fly allows for some neat instruction-saving tricks to simplify code by giving us very fine control over the Video Generator's output.</p>

<p>Assuming 4-color mode (16 2-bit pixels in the color pattern), the default behavior of <b>waitvid</b> can be implemented by simply setting <b>vscl</b> for <b>1 clock per pixel</b> and <b>16 clocks per frame</b>. This would result in the Video Generator printing 16 pixels, with each pixel outputting at a rate of 25.175 MHz. And this is in fact exactly how you would want to print the visible parts of an image at a 640x480 resolution @ 60 Hz: a 1:1 ratio of pixels to the pixel clock as God intended. So why would you bother changing it at all?</p>