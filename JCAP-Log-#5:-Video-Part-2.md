<h1>Video Part 2</h1>
<br>
<p align="center"><img src="https://cdn.instructables.com/FRB/OKYO/FW39KL7C/FRBOKYOFW39KL7C.MEDIUM.jpg" alt="Arcade Monitor"></p>
<h2>Video</h2>
<p>Easily the most complex aspect of JCAP, video output is the interface between the arcade game and user enjoyment. When working with tens of thousand of pixels, with multi-bit color depths, you can quickly reach <b>gigabytes</b> of video data that needs to be generated, stored, and processed (just take a look at the amount of video RAM (VRAM) modern graphics cards have). There are of course myriad methods and tricks to reducing the video data footprint, but before investigating those, the fundamental behavior of video itself must be understood.</p>

<p>As described in the previous log, JAMMA boards output video to the harness via a component video <b>RGBS</b> (<b>R</b>ed, <b>G</b>reen, <b>B</b>lue, and Composite <b>S</b>ync). This output has been often mislabeled as "CGA" or even "EGA", however there are very important differences. To understand why the confusion exists, a brief history lesson is necessary.</p>

<h3>CGA/EGA</h3>

<p align="center">
<br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/55/IBM_Color_Graphics_Adapter.jpg/1200px-IBM_Color_Graphics_Adapter.jpg" alt="CGA Board">
<br>
<p align="center"><b>CGA Display Board<b></p>
</p>
