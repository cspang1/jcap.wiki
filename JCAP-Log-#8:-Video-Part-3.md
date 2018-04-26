<p align="center"><img src="https://i.imgur.com/I91JdNO.png" alt="Original Ripped Pacman Sprites"></p>

<h1>Graphics Representation</h1>

<p>Knowing how to vomit pixels to a screen is only one side of the video generation coin. Equally important is how that data gets on the wire in the first place.</p>

<h2>Bitmapping</h2>

<p>The most obvious and straightforward method of storing video data is the bitmap: a contiguous region of memory with sequentially stored 1:1 sections of pixel data.</p>

<p align="center">
<br>
<img src="https://i.imgur.com/CfG4bgh.gif" alt="Basic Bitmapping Schema" align="center">
<br>
<p align="center"><b>Basic Bitmapping Schema<b></p>
</p>

<p>Just generate the bitmap between frames, then spit it out; easy to store, easy to index, easy to output. Decision made! Now let's just set aside some RAM to store it! So: (640 x 480 pixels) x 1 byte per pixel = <b>307,200 bytes</b>, or <b>300 kB</b>! That's 1000% the size of our available hub RAM, which also has to contain game and system code as well as all the other graphics resources! The only workaround would be attaching some external SRAM, which would have to be a slow serial connection due to the requisite address and data pins and would greatly increase physical complexity and unit cost of the final board, among other drawbacks and constraints. This precludes the use of pure bitmapping to manage our graphics.</p>

<h2>Tiles n' Sprites</h2>

<p>Fortunately, the solution to this problem goes back to the first arcade games in the mid 1970s. The basic concept is that a lot of the graphics in early 2D arcade and console games were repetitive; platforms and other environment features were built from the same smaller elements to generate more complex structures. Thus, a basic form of compression could be used to generate the game graphics from a palette of these frequently used elements.</p>

<p align="center">
<br>
<img src="https://i.imgur.com/H6KHTQj.png" alt="Zelda Tile Map" align="center">
<br>
<p align="center"><b>Zelda Tile Map<b></p>
</p>

<p>The main elements of the tile and map based graphics schema are the tile map, tile palette map, tile color palettes, sprite palette map, and sprite attribute table. The tile map </p>