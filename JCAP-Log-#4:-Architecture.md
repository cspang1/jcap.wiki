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

<h1>Low-level Design</h1>

<p>Applying this design paradigm to the JAMMA standard gives us more specific low-level attributes for each of the sub-systems: the input system will need to be able to interface with 16 user inputs and others, the video system will have to output an RGBS signal, the sound system will need to support mono audio, etc. However, the specifics of the low-level architecture of JCAP are not immediately obvious without an analysis of the target requirement for the system.</p>

<p>What video resolution(s) are we aiming to support? What sound generation method will we use? The answers to these questions will become apparent as we dive into the individual sub-systems and analyze the constraints of different paradigms and their solutions. A final low-level system diagram (and resultant PCB schematics) can and will be developed at that point.</p>