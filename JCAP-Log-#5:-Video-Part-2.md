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

<p align="center">
<br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/55/IBM_Color_Graphics_Adapter.jpg/1200px-IBM_Color_Graphics_Adapter.jpg" alt="CGA Board">
<br>
<p align="center"><b>CGA Display Board<b></p>
</p>
