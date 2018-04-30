<p align="center"><img src="https://i.imgur.com/mK8t9WK.jpg" alt="NES CPU-PPU Setup"></p>

<h1>Video System Implementation</h1>

<p>We finally have all the information we need to fully implement a VGA arcade graphics system, minus one final critical consideration. The main and cog RAM sizes and their constraint of the graphics representation solution have already been addressed, however the Propeller 1 core clock as it pertains to the pixel clock represents one final technical hurdle to overcome, and will ultimately define the high-level architecture of the system.</p>

<h2>Nanoseconds</h2>

<p>It is in no way shape or form an exaggeration to say that the timing of this video system on the Propeller 1 comes down to single nanoseconds. Let's look at the numbers to find out why...</p>

<p>Our 640x480 VGA pixel clock is 25.175 MHz, meaning our video generation circuit has to spit out a pixel every 40 nanoseconds. </p>

<p align="center">
<br>
<img src="https://i.imgur.com/rfhdCrW.gif" alt="Propeller Video Output">
<br>
<p align="center"><b>Propeller Video Output</b></p>
</p>