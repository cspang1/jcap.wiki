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
<p>In order to send the control input states to the Propeller, I decided on the 74HC165 asynchronous 8-bit parallel-to-serial shift register. It can be daisy-chained to extend the number of bits it can serialize without taking up more pins on the Propeller. The only ones needed are a clock, active-low parallel load, and output pin. The 74HC165 also has an active-low clock enable input, however this can simply be pulled low on the board. It operates by pulling the parallel load pin low to latch the signals on its data pins into an internal shift register, and then shifting them out one by one each time there's a rising edge on the clock pin. At the same time, bits are shifted into the register from the serial data input pin, allowing the ICs to be daisy-chained. Thanks to the very simple behavior of the 74HC165, it's easy to emulate via a verilog module. Therefore I decided to create one and connect a couple to the Propeller design on the FPGA to allow me to create a PASM routine to query them.</p>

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

<p>Using a simple testbench, two 74HC165s were connected, dummy data was loaded into each, and then parallel load and clock signals were applied to poll the units. The following waveform was produced proving the accuracy of the models with the test inputs: <b>1010101010101010</b>, <b>0101010101010101</b>, <b>1111000011110000</b>, and <b>0000111100001111</b>. Note the parallel load going low to load each new set of test inputs:</p>

<p align="center">
<br>
<img src="http://i.imgur.com/xu7VCOy.png" alt="74HC165 Verilog Model Waveform">
<br>
<p align="center"><b>74HC165 Verilog Model Waveform</b></p>
</p>