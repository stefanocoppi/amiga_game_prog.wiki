## Horizontal scrolling background

The game we want to create needs a background that slowly scrolls to the left.
To achieve this, we will use some features of the Amiga hardware.
The Amiga video processor can fine scroll the playfield up to a maximum of 16 pixels.
The idea of ​​the scrolling is to use this fine scroll until the maximum value of 16 pixels is reached (Scenario A in the figure below).
Note that as you scroll fine, column 0 becomes visible at the far right of the video window.
For a reason we'll explain later, the same 16 pixel wide column 0 must also be drawn at the far left of the video window.
At this point, it is possible to advance the pointer to the playfield by 2 bytes and reset the fine scroll value (Scenario B in the figure below).
Before using the fine scroll again, it is necessary to draw the new part of the background that will become visible thanks to the scroll.
To do this, we draw two columns 16 pixels wide, on the sides of the video window (Scenario C in the figure below).

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/background.drawio.png)

* Modalità Dual Playfield
* Concetto di tilemap
* Disegno di un tile
* Disegno di una colonna di tile
* inizializzazione dello schermo
* scroll dello sfondo
