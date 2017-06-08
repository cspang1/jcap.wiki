<h1>JAMMA</h1>
<br>
<p align="center"><img src="https://upload.wikimedia.org/wikipedia/fr/9/9c/JAMMA_Logo.jpg" alt="JAMMA"></p>
<h2>A Brief History of Arcade Games</h2>
<p>Before diving into a project focused on building a retro arcade cabinet from scratch, a basic knowledge of the storied history of video arcade games is necessary.</p>
<h3>The Pinball Machine</h3>
<p>The key word in "video arcade game" is actually not arcade, or game, but <i>video</i>. This is because arcade games themselves predate <i>PONG</i> and its ilk by decades. The first ever, <i>Baffle Ball</i>, was an early incarnation of modern pinball games, and was built all the way back in 1931. Over the next couple of decades, other coin-clot based amusement machines such as jukeboxes and slots started to gain a foothold in American culture. The problem though was the perception of these machine's connection (either implicit or explicit) with gambling.</p>

<p align="center">
<br>
<img src="http://p2.la-img.com/1171/22305/7743402_1_l.jpg" alt="Baffle Ball">
<br>
<p align="center"><b>Baffle Ball<b></p>
</p>

<p>The question was whether or not pinball machines were a "game of chance". And with the combination of cash payouts and the lack of user control, this debate was often lost by the amusement industry. The controversy even lead to New York Mayor Fiorello LaGuardia enacting a prohibition on the machines in 1942 city-wide that would remain into effect until 1976! Therefore the industry gradually divorced itself from monetary reward, opting instead to circumvent gambling laws by offering prizes such as gum as compensation instead (the advent of the gumball machine). This didn't however do anything to assuage the sentiment among many that the youth would be "corrupted" by the machines due to their perception as a gateway to gambling, and as a result pinball bans swept the nation throughout the 40s.</p>

<p align="center">
<br>
<img src="http://68.media.tumblr.com/c1f00981cdc131adf1bde921e4762830/tumblr_inline_mzs0p5FjNQ1swe3vk.jpg" alt="LaGuardia Smashing Pinball Machine">
<br>
<p align="center"><b>Infamous Photo of Mayor LaGuardia Smashing a Pinball Machine<b></p>
</p>

<p>It took the addition of user-control in the form of flippers to start to bring the machines into a better light. The stigma remained, but the innovation signaled the beginning of the transition from games of chance into games of skill. Pinball remained illegal in many areas for years afterwards, and where it wasn't illegal, heavy taxes and regulations limited their use. The pinball machine became a symbol of "rebelling" for youth, spawning cultural tropes such as The Fonz from <i>Happy Days</i>. The controversy surrounding pinball and other coin-operated games largely remained straight through to the 70s. Unfortunately for pinball, however, just as it was finally shaking the stigmas and regaining legalized status, a new force of coin-operated amusement smashed into and permeated American culture like a tidal wave.</p>

<h3>The Video Arcade Game</h3>

<p> 

<h2>What is JAMMA?</h2>
<p>Before 1985, most arcade cabinets contained components (printed circuit boards (PCBs), control interfaces, video and sound standards, and power supplies) that were either custom-built or disparate in their implementation. This meant that arcade cabinets were categorically non plug-and-play, so swapping out a different game into a cabinet required a sometimes complete reconfiguration of the internals and therefore a necessarily capable and knowledgeable operator. A need for standardization was recognized, and JAMMA was born.</p>

<p align="center">
<br>
<img src="http://www.crazykong.com/pcbs/P%20-%20S/Pong.pcb.jpg" alt="PONG PCB">
<br>
<p align="center"><b>Original PONG PCB (pre-JAMMA)<b></p>
</p>

<p>JAMMA actually represents a who just as much as it does a what: it's the abbreviation for the Japanese Amusement Machine and Marketing Association. Founded in the early 1980s and headquartered in Tokyo, JAMMA is a trade organization run by representatives of several big-name arcade game manufacturers such as Namco Bandai, Sega, Capcom, Konami, and others.</p>

<p>JAMMA developed a standard for wiring arcade game PCBs to the peripherals of arcade machines, so that anyone could swap out games within the cabinets with others in a way that required a bare minimum of effort and experience. Game PCBs developed by these companies began soon after, with the few external manufacturers quickly following suit. Such it was that by the 1990s, the majority of arcade games and cabinets were built to JAMMA specifications.</p>

<h2>How does it work?</h2>

<p>JAMMA can be thought of in simplest terms as a specification that defines the various inputs and outputs required by a game PCB to interact with the controls, video, and sound in the arcade cabinet. The standard defines 56 specific inputs and outputs on the PCB, and their location on the connector "harness" that attaches the board to the rest of the machine:</p>

<p align="center">
<img src="http://www.coinplaysa.com/images/Gamma.jpg" alt="JAMMA Pinout">
<br>
<p align="center"><b>JAMMA Pinout Diagram<b></p>
</p>

<p>The smaller section of the connector represents the pins required for power to the board (from the arcade power supply) in the form of several +5 volt pins (used for the integrated circuits (ICs) such as memory, as well as the microcontroller controlling the game), +12 volt pins (used on some boards for sound amplification), and -5 volt pins (used on a few boards for audio as well, to power operational amplifiers).</p>

<p align="center">
<img src="https://paradisearcadeshop.com/2410-thickbox_default/arcade-jamma-wiring-harness.jpg" alt="JAMMA Harness">
<br>
<p align="center"><b>JAMMA Harness<b></p>
</p>

<p>The larger section of the connector is where the party is. The coin counter pins provide a means for a mechanical counter to be incremented within the machine (for the benefit of the machine owner/operator). The lock out coil pins control the lock outs which are features in many coin mechanisms, which prevent redirect inserted coins to the coin return when activated. The speaker (-) and (+) pins are the outputs for sound, and output a mono-channel signal. The video red, green, blue, and sync pins represent the outputs for a basic 15kHz analog video signal analogous to the IBM Color Graphics Adapter format (CGA) but without the color limitations. The tilt pin is used for a tilt sensor, to let the cabinet know when the player is getting a bit too handsy. The test pin attaches to a button used to virtually insert a coin (without incrementing the counter). The service pin is connected to a button which in most systems brings up the contents of the read only memory (ROM). The coin switch pins attach to the actual detector in the coin mechanism to increment the number of credits. The remainder of the pins attach to the human interface components of the board such as the joystick and buttons.</p>

<p align="center">
<img src="http://ci-cdn.23bits.com/_s/7/14/si-130909143003-960.jpg" alt="Original Simpsons JAMMA PCB">
<br>
<p align="center"><b>Original "The Simpsons" JAMMA PCB<b></p>
</p> 

<p>Important to note is that the digital signals both into and out of the board are considered "active low". This means that their inactive state is when they are "seeing" the reference voltage on the board, and are considered "activated" when they are pulled to ground and "see" zero volts.</p>

<p>Knowing the inputs and outputs required to interface with a game PCB via the JAMMA standard tells us exactly what peripherals are needed within the cabinet, and by extension what signals need to be present on the game board.</p>