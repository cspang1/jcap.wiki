<h1>Video Part 2</h1>
<br>
<p align="center"><img src="http://s13.postimg.org/gvpwb1rbb/VGA_signal_format.gif" alt="VGA Waveform"></p>
<h2>VGA Video Generation</h2>
<p>The first video mode to be developed is VGA, due to the wide availability and accessibility of VGA monitors for testing and verification. Knocking out the VGA driver first will anable any potential contributers to more easily work with the project. The question has arisn as to why I don't just repurpose or reuse existing video drivers, and the answer is two-fold:
<ul>
<li>I want to be able to tailor the graphics driver from scratch as directly as possible for retro arcade games, and</li>
<li>It's a good learning experience in the fields of graphics development and assembly programming</li>
</ul>
Some more detailed information on VGA timing is necessary to produce the signals programatically.
</p>

<h3>VGA Timings</h3>

<p>Using the target classic arcade resolution of <b>288 x 224</b>, the following characteristics can be enumerated</p>

<table>
<caption>VGA Signal Timing</caption>
    <tr>
       <th>Resolution</th>
         <td>288 x 224</td>
    </tr>
    <tr>
       <th>Horizontal Frequency</th>
          <td>31.55 kHz</td>
    </tr>
    <tr>
       <th>Vertical Frequency</th>
          <td>60 Hz</td>
    </tr>
</table>

<p>However, to begin development, a more standard video resolution will be targeted from which more esoteric ones such as that above can be extrapolated</p>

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

<p>Starting with the more standard resolution ensures that any problems encountered during development aren't due to an incompatibility with the test monitor/equipment.</p>

<p align="center">
<br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/55/IBM_Color_Graphics_Adapter.jpg/1200px-IBM_Color_Graphics_Adapter.jpg" alt="CGA Board">
<br>
<p align="center"><b>CGA Display Board<b></p>
</p>

<img src="https://i.imgur.com/dysN99I.png" alt="VGA Signal Waveform 1">
<img src="https://i.imgur.com/4YO03P8.png" alt="VGA Signal Waveform 2">
<img src="https://i.imgur.com/MSFUjeV.png" alt="VGA Signal Waveform 3">
<img src="https://i.imgur.com/oB0AHgj.png" alt="VGA Signal Waveform 4">

