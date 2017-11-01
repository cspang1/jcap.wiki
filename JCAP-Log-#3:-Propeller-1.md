<br>
<p align="center"><img src="http://www.hobbytronics.co.uk/image/cache/data/parallax/propeller-p8x32a-q44-500x500.jpg" alt="Propeller 1 Microcontroller"></p>

<h1>What is the Propeller 1?</h1>

<p>The  Propeller 1 (officially known as the P8X32A) is an impressive 8-core microcontroller programmed using either a high-level proprietary language called <a href="http://learn.parallax.com/projects/propeller-spin-language">Spin<a>, or a form of assembly called <a href="https://lamestation.atlassian.net/wiki/display/PASM/Propeller+Assembly+Manual+Home">PASM</a>. A large array of standard programming languages are also able to be compiled for the Propeller, most notably <a href="http://learn.parallax.com/tutorials/propeller-c">C</a>.</p> 

<p>The P8X32A works by implementing a round-robin exlusive resource access methodology via a rotating "hub", which switches shared resource access between each of the 8 individual processors, called "cogs":</p>

<p align="center">
<br>
<img src="http://demin.ws/blog/english/2012/11/22/personal-mini-computer-on-parallax-propeller/propeller-block-large.jpg" alt="P8X32A" align="center">
<br>
<p align="center"><b>Propeller 1 Block Diagram<b></p>
</p>

<p>The most significant benefit and primary reason for using the Propeller as the backbone for JCAP is its implementation of video generation hardware within each cog. This reduces development time, and introduces a level of security and confidence in the hardware concerning the ablity to generate a VGA and/or composite TV video signal:</p>

<p align="center">
<br>
<img src="https://i.stack.imgur.com/MErlN.jpg" align="center">
<br>
<p align="center"><bP8X32A Video Schematic<b></p>
</p>

<p>Additionally, several other projects using the Propeller as a foundation for a video game system (such as the <a href="https://www.parallax.com/sites/default/files/downloads/32360-Hydra-Game-Dev-Manual-v1.0.1.pdf">HYDRA Game Development Kit</a>) have proven the microcontroller's abilities and make it a perfect fit for this project.</p>

<p align="center">
<br>
<img src="http://www.crazykong.com/pcbs/P%20-%20S/Pong.pcb.jpg" alt="PONG PCB">
<br>
<p align="center"><b>Original PONG PCB (pre-JAMMA)<b></p>
</p>