<h1>Input System</h1>

<br>
<p align="center"><img src="https://www.homeleisuredirect.com/Assets/HLD/User/7170-Pac-Man%20Arcade%20Controls%202.jpg" alt="Arcade Controls"></p>

<h2>Arcade Controls</h2>

<p>Every arcade game needs a way for the user to actually interact with it, through the use of joysticks and buttons and trackballs and steering wheels and more. Based on the JAMMA connector, I've decided to implement ALL of the possible basic user controls for player 1 and player 2: joystick up, down, left, and right, start button, and buttons 1, 2, and 3. This means 16 controls total, which conveniently enough fits perfectly into a 16-bit WORD on the Propeller. The state of service, tilt, and test switches will also need to be queried, with their values likely going into a status register. For now we'll ignore these and focus on strictly the player controls. But with 16 inputs, assigning a Propeller pin to each one would mean losing half of the GPIO pins to just input. This won't do, with video and sound and other peripheral interfaces still to be added. Therefore I'm taking a leaf out of Nintendo's book and emulating the Nintendo Entertainment System's (NES) input system. The controller takes the 8 button inputs, loads them into a parallel-to-serial shift register, and sends them out to the NES one-by-one. This means the difference between 16 pins and as few as 3!</p>

<p align="center">
<br>
<img src="http://truechiptilldeath.com/wp-content/uploads/2009/11/inside_controller.jpg" alt="Inside of NES Controller">
<br>
<p align="center"><b>Inside of NES Controller - Notice the Shift Register IC</b></p>
</p>

<h3>The 74HC165</h3>
<p>In order to send the control input states to the Propeller, I decided on the <a href="https://assets.nexperia.com/documents/data-sheet/74HC_HCT165.pdf">74HC165 asynchronous 8-bit parallel-to-serial shift register</a>. It can be daisy-chained to extend the number of bits it can serialize without taking up more pins on the Propeller. The only ones needed are a clock, active-low parallel load, and output pin. The 74HC165 also has an active-low clock enable input, however this can simply be pulled low on the board. It operates by pulling the parallel load pin low to latch the signals on its data pins into an internal shift register, and then shifting them out one by one each time there's a rising edge on the clock pin. At the same time, bits are shifted into the register from the serial data input pin, allowing the ICs to be daisy-chained. Thanks to the very simple behavior of the 74HC165, it's easy to emulate via a verilog module. Therefore I decided to create one and connect a couple to the Propeller design on the FPGA to allow me to create a PASM routine to query them.</p>

<p align="center">
<br>
<img src="https://www.gammon.com.au/images/74HC165_pinouts.png" alt="74HC165">
<br>
<p align="center"><b>75HC165 Shift Register</b></p>
</p>

<h3>The Verilog Model</h3>
<p>The resulting verilog code is short enough to display here, but can also be found on the <b>wip/input</b> branch in <b>Dev/Input/Hardware/74HC165.v</b>:</p>

	`timescale 1 ns/1 ns

	module ic_74HC165 (
		PL_n, CP, Q7_n, Q7, DS, DN, CE_n
	);

		// Pin definitions
		input wire PL_n;		// Asynchronous parallel load input (active low)
		input wire CP;			// Clock input
		input wire DS;			// Serial data input
		input wire [7:0] DN;		// Parallel data inputs
		input wire CE_n;		// Clock enable input (active low)
		output wire Q7_n;		// Complimentary serial output
		output wire Q7;			// Serial output

		// Timing characteristics
		parameter T_PD_C_Q7 = 16;				// CP/CE_n to Q7/Q7_n propogation delay
		parameter T_PD_PL_Q7 = 15;				// PL_n to Q7/Q7_n propogation delay
		parameter T_PD_D7_Q7 = 11;				// D7 to Q7/Q7_n propogation delay
		parameter T_PD_PL_D7 = T_PD_PL_Q7 - T_PD_D7_Q7;		// PL_n to D7 propogation delay

		// Functional characteristics
		reg [7:0] shift_reg;				// Internal shift register
		assign #T_PD_D7_Q7 Q7 = shift_reg[7];		// Output MSB of shift register
		assign #T_PD_D7_Q7 Q7_n = ~shift_reg[7];	// Output complimentary MSB of shift register

		always @ (posedge CP or negedge PL_n) begin	// Pos clock edge triggered/async parallel load
			if (!PL_n) begin
				#T_PD_PL_D7 shift_reg = DN;	// Load parallel inputs into internal shift register
			end else if (!CE_n) begin		// Active low clock enable
				shift_reg = shift_reg << 1;	// Shift internal register
				shift_reg[0] = DS;		// Shift in from serial in 
			end
		end

	endmodule

<p>Using a simple testbench, two 74HC165s were connected, dummy data was loaded into each, and then parallel load and clock signals were applied to poll the units. The following waveform was produced proving the accuracy of the models with the test inputs <b>1010101010101010</b> (several more were used however they are not shown here). Note the parallel load going low to latch the test inputs:</p>

<p align="center">
<br>
<img src="http://i.imgur.com/qbU7SEW.png" alt="74HC165 Verilog Model Waveform">
<br>
<p align="center"><b>74HC165 Verilog Model Waveform</b></p>
</p>

<p>With the accuracy of the verilog model verified, it was time to connect it to the Propeller on the FPGA.</p>

<h3>Integrating the Model</h3>
<p>To test the design with the Propeller, an include file was generated from the 74HC165.v model and was used to instantiate two of the units in the P8X32A top-level AHDL top.tdf file via the Quartus Prime IDE. Then all that had to be done was connect the appropriate pins of the virtual 74HC165s to the Propeller and DE0-Nano GPIO pins, compile and synthesize the design, and load it onto the DE0-Nano's EEPROM. In this configuration, power-cycling the board will always result in the Propeller model with attached 74HC165s being loaded onto the FPGA. Next came getting the Propeller to generate the right signals and interact with the shift registers to poll the user inputs. This was a relatively simple exercise in PASM, to generate the clock and parallel load pin signals and reading the resulting state of the output pin.
 The following simple code was written to perform this action:</p>

	DAT        
		org             0
	{{
	The "input" routine interfaces with the arcade controls via the 74HC165s
	}}
	input   or              dira,   Pin_outs        ' Set output pins
		andn            dira,   Pin_Q7          ' Set input pin
		andn            outa,   Pin_CE_n        ' Drive clock enable pin low
		mov             Inptr,  par             ' Load Main RAM input_state address into Inptr
		mov             Tltptr, par             ' Load Main RAM input_state address into Tltptr
		add             Tltptr, #2              ' Increment Tltptr to point to tilt_state in Main RAM          
	{{
	The "poll" subroutine represents the entire process of latching and then pulsing the 74HC165s
	}}
	:poll   andn            outa,   Pin_CP          ' Drive clock pin low
		andn            outa,   Pin_PL_n        ' Drive parallel load pin low
		or              outa,   Pin_PL_n        ' Drive parallel load pin high           
		mov             Count,  #15             ' Load number of 74HC165 polls into register
	{{
	The "dsin" subroutine performs the individual clock pulses to retrieve the bits from the 74HC165s
	}}
	:dsin   or              outa,   Pin_CP          ' Drive clock pin high
		andn            outa,   Pin_CP          ' Drive clock pin low
		test            Pin_Q7, ina wc          ' Poll and carry state of Pin_Q7
		rcl             Inputs, #1              ' Shift Pin_Q7 state in Inputs register             
		djnz            Count,  #:dsin          ' Repeat to retrieve all 16 bits
		or              outa,   Pin_CP          ' Drive clock pin high
		andn            outa,   Pin_CP          ' Drive clock pin low
		test            Pin_Q7, ina wc          ' Poll and carry state of Pin_Q7
		wrword          Inputs, Inptr           ' Write Inputs to Main RAM input_state register
		rcl             Inputs, #1              ' Shift tilt state in Inputs register
		and             Inputs, #1              ' Isolate tilt state
		wrbyte          Inputs, Tltptr          ' Write tilt state to Main RAM 
		jmp             #:poll                  ' Loop infinitely
	Pin_CP        long      |< 0                    ' 74HC165 clock pin bitmask
	Pin_CE_n      long      |< 1                    ' 74HC165 clock enable pin bitmask
	Pin_PL_n      long      |< 2                    ' 74HC165 parallel load pin bitmask
	Pin_outs      long      |< 0 | |< 1 | |< 2      ' Set output pin bitmask                      
	Pin_Q7        long      |< 12                   ' 74HC165 serial output pin bitmask
	Inptr         res       1                       ' Pointer to input_state register in Main RAM
	Tltptr        res       1                       ' Pointer to tilt_state register in Main RAM
	Count         res       1                       ' 74HC165 clock pulse count
	Inputs        res       1                       ' Control input shift register
		fit

<p>A proof-of-concept feature was implemented in the code as well: polling an extra input, in this case a tilt sensor, by connecting it to the serial data input pin of the first 74HC165. This essentially gave me an extra bit to be able to shift in, for a total of 17. Additionally, the code performs the task of storing the input and tilt states into an address in Main RAM for use by game logic in other cogs. Using an Analog Discovery logic analyzer, the same test input (<b>1010101010101010</b>) was applied with the addition of a high tilt sensor input on the end, resulting in the following waveform:</p>

<p align="center">
<br>
<img src="http://i.imgur.com/qIZWNXT.png" alt="74HC165 FPGA Waveform">
<br>
<p align="center"><b>74HC165 FPGA Waveform</b></p>
</p>

<p>Notice how this and the verilog simulation waveform are practically identical, showcasing the value and accuracy of verilog simulation and FPGA development. To verify that the values were being stored in and could be retrieved from Main RAM by other cogs, a small testing routine was written to display the state of the user inputs on the DE0-Nano's 8 LEDs (only the first 8 of the 16 input bits were displayed, with a feature added to switch to displaying the status register where the tilt state was stored). This test confirmed that the input system worked perfectly, and could now be used to provide user inputs to any other code running on the Propeller:</p>

<p align="center">
<br>
<img src="http://i.imgur.com/tmjefYB.jpg" alt="DE0-Nano LEDs Displaying User Inputs">
<br>
<p align="center"><b>DE0-Nano LEDs Displaying User Inputs</b></p>
</p>