## Horizontal scrolling background

The game we want to create needs a background that slowly scrolls to the left.
To achieve this, we will use some features of the Amiga hardware.
The Amiga video processor can fine scroll the playfield up to a maximum of 16 pixels.

The idea of ​​the scrolling is to use this fine scroll until the maximum value of 16 pixels is reached (**Scenario A** in the figure below).
Note that as you scroll fine, column 0 becomes visible at the far right of the video window.
For a reason we'll explain later, the same 16 pixel wide column 0 must also be drawn at the far left of the video window.

At this point, it is possible to advance the pointer to the playfield by 2 bytes and reset the fine scroll value (**Scenario B** in the figure below).
Before using the fine scroll again, it is necessary to draw the new part of the background that will become visible thanks to the scroll.
To do this, we draw two columns 16 pixels wide,marked with the letter "A", on the sides of the video window.

This process must be repeated several times (**Scenario C** in the figure below), until the video window reaches the right edge of the playfield (**Scenario D** in the figure below). When we are in the situation of scenario D of the figure below, note that the content of the video window is also found in the non-visible part of the playfield.
So, if we move the pointer to the playfields in the position of the orange arrow, the video window is moved back, but the player has no way of noticing it since the content does not change.
However, at this point it is possible to start the process seen again from the beginning and therefore continue with the scrolling of the background.

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/background.drawio.png)


* Scorrimento basato sul Blitter
* Uso di una mappa grande quanto l'intero livello
* Scroll infinito
* Scroll basato su due schermi affiancati
* Copia colonne dalla mappa
* Nascondere i primi 16 pixel per eliminare il disturbo
* Double buffering
* Attendere una linea del raster
* Vertical Blank