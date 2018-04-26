<p align="center"><img src="https://i.imgur.com/I91JdNO.png" alt="Original Ripped Pacman Sprites"></p>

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