<p align="center"><img src="https://i.imgur.com/QzIsbxw.jpg" alt="JCAP Architecture"></p>

<h1>High-level Design</h1>

<p>Before initiating development, a high-level design for the project should be established. Fundamentally, an arcade game can be broken down into 4 major sub-systems:</p>

1. Input system - the hardware and software which involves polling and storing the states of various physical inputs
2. Video system - the hardware and software responsible for displaying graphics (tiles and sprites) to a screen
3. Sound system - the hardware and software used to generate game audio
4. Game system - the software which accepts data from the input system, and uses it to manipulate sprites and tiles for display by the video system and play audio via the sound system; essentially, the game logic

<p align="center">
<br>
<img src="https://i.imgur.com/3Jrt5ys.png" alt="JCAP High-level Block Diagram" align="center">
<br>
<p align="center"><b>JCAP High-level Block Diagram<b></p>
</p>

<p>Applying this design paradigm to the JAMMA standard gives us more specific attributes for each of the sub-systems.</p>

<h2>Input System</h2>

<p>The most straight-forward element of the design, the input system will have to be able to interface with:</p>

* 16 user inputs 
* Tilt switch
* Service switch
* Test switch
* 2 coin switches
* 2 coin counters (outputs)
* 2 coin lockout coils (outputs)

<p>With a total of 30 I/O values, the entire I/O bus fits nicely within a 32-bit Propeller <b>long</b>. These values will have to be either polled and stored into hub RAM (for the inputs) or manipulated and outputted from hub RAM (for the outputs).</p>

<h2>Video System</h2>

<p>The JAMMA standard outputs analog RGB video at 15 kHz (similar to the CGA video signal, but without the same color restrictions). </p>