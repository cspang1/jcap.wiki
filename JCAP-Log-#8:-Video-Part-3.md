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

<p>The underlying concept of the tile-mapped system is basically splitting the screen into fewer discrete areas of pixels, called tiles, and referencing those areas to a palette which represents the visual details of the tiles themselves. The screen area can feasibly be broken down into any dimensioned tiles, but the most common are 8x8 and 16x16 pixels. This means that a screen size of 640x480 broken down into 8x8 tiles will turn into a 40x30 tile screen, represented by a 40x30 tile map. Each tile can then be pointed at a tile in the tile palette which is rendered in that position by the graphics engine. This introduces the first major components of the tile map system: the tile map, tile palette map, and tile color palette map.</p>

<h3>Tile Map</h3>

<p align="center">
<br>
<img src="https://i.imgur.com/ul4Pjli.png" alt="Tile Mapping Example" align="center">
<br>
<p align="center"><b>Tile Mapping Example<b></p>
</p>

<p>By referencing fewer screen locations (i.e. tiles) with repetitive reference data (i.e. tile palettes and color palettes) we drastically reduce our graphics resources memory footprint. If we represent each tile in the tile map by one 16-bit word, and use 1 byte to index the tile palette and 1 byte to index the color palette, we can address 2^8 or 256 tiles in the tile palette and the same for the color palette while only using 30x40x2≈2kB of memory for the tile map (not taking into account the size of the palettes yet)! That's not bad at all, considering a major element of tile mapping is using fewer tile elements repetitively to build more complex graphics.</p>

<p align="center">
<br>
<img src="https://i.imgur.com/coJjbz3.png" alt="Tile Map Entry" align="center">
<br>
<p align="center"><b>Tile Map Entry<b></p>
</p>

<h3>Tile and Color Palette Map</h3>

<p>For the entries in the tile palette map, each tile's pixels are represented by 4 bits, meaning that each pixel can be colored by 2^4=16 possible colors. This results in tile palette map entries that are (for 8x8 pixel tiles) 8x8x4=256 bits, or 32 bytes each. The colors for each pixel are determined by taking the tile color palette index from the tile map entry and addressing that palette using the color index specified by the pixel in the tile palette map. For example, the top left tile of the screen could have a tile palette index of 2 and a color palette index of 5. To render this tile, the graphics engine will look at the 3rd palette in the tile palette map (hey are zero-indexed), then iterate through the 4-bit pixels in the palette. It will use each 4-bit pixel entry to choose one of 16 colors from the 6th color palette in the color palette map. These will be the colors displayed on the screen.</p>

<p align="center">
<br>
<img src="https://i.imgur.com/xYgSyan.png" alt="Tile Color Palette Map" align="center">
<br>
<p align="center"><b>Tile Color Palette Map Example (using 4 instead of 16 colors per palette)<b></p>
</p>

<p>That's a lot of indirection, somewhat convoluted, and requires a lot of processing in real time. But the amount of memory we save is more than worth the effort. Assuming we need all 256 color palettes (extremely unlikely), all 256 tile palettes (very unlikely), and a single tile map, we would only be consuming less than 15 kB of memory! </p>