<h1>Arcade Specs - Video</h1>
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

<p><b>CGA</b> (<b>C</b>olor <b>G</b>raphics <b>A</b>dapter) is a color graphics adapter introduced by IBM in 1981, and was in fact the first graphics card for the IBM PC. As a result, it became that computer's first color computer display standard. It quickly spread as a widely supported video output format by most of the major computer manufacturers, even through the 1990s. It featured a digital output (each color was either 1 "on" or 0 "off") and several display modes, ranging from 40x25 text modes to 640x200 2-color modes. This is where the shortfall of the adapter becomes apparent. Due to its limited 16K of video memory, it could only support a limited color resolution, with even the 320x200 mode only supporting 4 colors. It attempted to alleviate this constraint by using a switchable color palette, but the limitation still existed. The output of CGA is considered <b>standard resolution</b>.</p>

<p align="center">
<br>
<img src="http://www.welovedosgames.net/images/images/prince_cga.png" alt="CGA Prince of Persia Game Screen">
<br>
<p align="center"><b>CGA Prince of Persia Game Screen<b></p>
</p>

<p>As you can see from this screenshot of <i>Prince of Persia 1</i> run in CGA graphics mode, only 4 colors are available: cyan, magenta, black, and white. Other 16 bit palettes existed, and some games even switched between them dynamically during play, however none of them are particularly attractive.</p>

<p><b>EGA</b> (<b>E</b>nhanced <b>G</b>raphics <b>A</b>dapter), released in 1984, succeeded CGA. It is identical to CGA in terms of its functionality, but differs by supporting greater color and pixel resolutions due to better hardware and faster timing, and is considered to output <b>medium resolution</b> video. Relatively few arcade games used medium resolution, so CGA will be the focus of this discussion.</p>

<p align="center">
<br>
<img src="http://www.welovedosgames.net/images/images/prince_ega.png" alt="EGA Prince of Persia Game Screen">
<br>
<p align="center"><b>EGA Prince of Persia Game Screen<b></p>
</p>

<h3>Video Signal Characteristics</h3>

<p>CGA adapters use a DE-9 connector with red, green, blue, horizontal sync, and vertical sync signals. The only difference between it and RGBS is the fact that the two sync signals are simply combined into a composite sync for RGBS. The horizontal frequency (the rate at which each line is drawn on the screen) is ~15 kHz, and the vertical frequency (the rate at which an entire screen is drawn) is 60 Hz. Incidentally, JAMMA also outputs a 15 kHz x 60 Hz RGBS signal. The similarities between the signals and timings are the sources of confusion between RGBS and CGA, however the similarities end there.</p>

<p align="center">
<br>
<img src="http://g01.a.alicdn.com/kf/UT8cCyAXh0bXXagOFbXE/112604074/UT8cCyAXh0bXXagOFbXE.jpg" alt="CGA DE-9 Connector">
<br>
<p align="center"><b>CGA DE-9 Connector</b></p>
</p>

<p>RGBS is an analogue signal, as opposed to CGA's digital. Discrete voltages between 0 V and .7 V are outputted to each of the RGBS color pins via a digital-to-analog circuit (DAC, which converts binary numbers to analog voltage equivalents) to represent different intensities of each color. Combined, these signals represent RGB colors with a color resolution representative of the bits applied to each color's DAC (for example, classic 8-bit graphics were in the form of <b>RRRGGGBB</b>, so 3 bits for red and green and 2 for blue for a total of 8 bits per pixel). Additionally, the color limitations of 2 bits per pixel (bpp) and 16-bit color palettes do not apply to RGBS. These limitations were symptoms of the adapter's hardware. When talking about RGBS vs. CGA, you're talking about a signal protocol vs. a physical adapter respectively. The only limits to the color resolution via RGBS is what your driving hardware is able to produce.</p>

<h3>Resolutions</h3>
<p>When it comes to standard arcade game resolutions from the 80s, the horizontal and vertical sync rates come into play. Practically, the maximum vertical resolution you can achieve without interlacing (drawing every other line and switching each vertical sync) is <b>15.75 kHz / 60 Hz = 262 lines</b>. WITH interlacing, this can be increased to <b>262 lines * 2 = 524 lines</b>. Unfortunately, this doesn't mean that you can visibly see 262 or 524 lines of image on your monitor. When it comes to monitors rendering images, there is a concept called <b>blanking</b> to take into account.</p>

<p align="center">
<br>
<img src="http://img.tfd.com/cde/INTERLAC.GIF" alt="Progressive vs. Interlaced">
<br>
<p align="center"><b>Progressive vs. Interlaced Scanning</b></p>
</p>

<p>Blanking (also referred to as blanking interval or retrace) is an almost anachronistic feature that is rooted in the old cathode ray tube monitors. Within these monitors a beam of electrons was deflected back and forth across a phosphor coating on the inside of the screen, causing them to light up with the colors we see. This beam is driven by magnetic coils, and due to the effects of inductive inertia the coils are unable to instantaneously deflect the beam from the end of a line to the beginning of the next, or from the bottom of the screen to the top. During these periods of movement, we have blanking. In modern monitors, this blanking time isn't electrically necessary, however it has remained due to the timing standards it has defined for various video signals as well as the time it provides to generate further video data.</p>

<p align="center">
<br>
<img src="https://www.maximintegrated.com/en/images/appnotes/3578/3578Fig05.gif" alt="Blanking">
<br>
<p align="center"><b>Screen Blanking</b></p>
</p>

<p>Within these blanking periods, there are two (again, somewhat anachronistic) events called the <b>front porch</b> and <b>back porch</b>. These are short periods of time before (front porch) and after (back porch) the horizontal and vertical sync pulses where the RGB signals are driven low (i.e. no video). These events were necessary in CRTs because the act of whipping the electron beam from one side of the screen to the other is rather violent, and causes the beam to "wobble". By adding extra blanking lines on the porch, this wobble can be allowed to subside before beginning to draw the actual images. The need for porches has been somewhat removed with the advent of LCDs, which don't have electron guns, however they have remained once again for the standard's sake and are used for positioning the image on the screen instead in many cases.</p>

<p align="center">
<br>
<img src="http://nathandumont.com/files/images/vga_regions_1.png" alt="Anatomy of Screen">
<br>
<p align="center"><b>Anatomy of Screen with Syncs and Porches</b></p>
</p>

<p>So what is the significance of all this? Well, it turns out a lot of different JAMMA games ran at different vertical resolutions based on the number of blanking lines:</p>

<p align="center"><b>
262 lines (192 active + <i>70 blanking</i>) x 60 Hz = 15.7 kHz (a few games)<br>
262 lines (224 active + <i>38 blanking</i>) x 60 Hz = 15.7 kHz (most games)<br>
262 lines (240 active + <i>22 blanking</i>) x 60 Hz = 15.7 kHz (many games)<br>
</b></p>

<p>Based on this information it would appear that the vast majority of 15 kHz arcade monitors in the days of JAMMA required at least between 22 and 38 lines worth of blanking to be able to re-position the electron gun at the top of the screen, and most JAMMA games therefore were designed to be compatible with these monitors.</p>

<h3>VGA</h3>

<p align="center">
<br>
<img src="http://www.davesarcade.com/images/monitors/vga/6.jpg" alt="JAMMA board outputting VGA video">
<br>
<p align="center"><b>JAMMA Board Outputting VGA Video</b></p>
</p>

<p><b>VGA</b> (<b>V</b>ideo<b>G</b>raphics <b>A</b>rray), proceeded EGA and up until quite recently was the defacto standard for <b>high resolution</b> video (now replaced for the most part by standards such as DVI, HDMI, DisplayPort, and others). It features a ~31 kHz horizontal sync rate, meaning it can display double the vertical resolution of CGA. A typical VGA system can produce displays with any combination of:</p>

<p><b>512 to 800 pixels wide, in 16 colors (including 640, 704, 720, 736, 768...), or<br>
256 to 400 pixels wide, in 256 colors (including 320, 360, 384...)</b><br>
with<br>
<b>200, or 350 to 410 vertical lines (including 400-line) at 70 Hz refresh rate, or<br>
224 to 256, or 448 to 512 lines (including 240 or 480-line) at 60 Hz refresh rate<br>
512 to 600 lines at reduced vertical refresh rates (down to 50 Hz, and including e.g. 528, 544, 552, 560, 576-line)</b><br>
</p>

And that's about all that's applicably unique to VGA. It provides a nice range of resolutions at different refresh rates, and more importantly, is extremely easy these days to find supported in a monitor.

<h3>Etc.</h3>
<p>A couple final notes:</p>

<p>1. Many early games only displayed monochrome graphics, meaning a pixel was only either on or off, one color or the other (usually black and white). This was again a symptom of memory limitations. Today this mode can be taken advantage of to display at larger resolutions than with color graphics, when detail is more important than aesthetics.</p>

<p>2. There is a graphics standard between CGA's (15.75 kHz) "standard" and EGA's (25 kHz) "medium" resolutions: the 16.5 kHz <b>extended resolution</b>. It was virtually never used by arcade games, but now you know.

<h2>Conclusion</h2>

<p align="center">
<br>
<img src="https://pbs.twimg.com/media/B0BX6n1CUAARP_S.jpg:large" alt="Various Video Formats">
<br>
<p align="center"><b>Various Video Formats</b></p>
</p>

<p>For the purposes of JCAP, a 15 kHz RGBS video output via the JAMMA connector is a given. Many classic arcade games such as <i>Pac-Man</i> and <i>Galaga</i> output a 15 kHz 224x288 pixel (in vertical orientation) video signal, so that will likely be the project baseline. Additionally, some flavor of VGA output will also be supported for use when a 15 kHz monitor isn't available. The actual implementation of these drivers will be on standby, as this informationg is really meant to help paint a high-level picture of JCAP. For now, an understanding of the various nuances of retro video signals is sufficient.</p>