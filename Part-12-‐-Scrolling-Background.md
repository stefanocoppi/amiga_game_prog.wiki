## Blitter-based scrolling
The video game we are creating, a clone of the famous shoot'em up R-Type, requires the background to scroll to the left.

The scrolling technique we want to use is based on Blitter. The reason is that the code is simpler when you combine scrolling with sprite drawing. In fact, since we completely redraw the background at each frame, we can simply draw the sprites over the background without worrying about restoring the background. Also, managing hardware scrolling together with double buffering is very complex. In this tutorial we will not use advanced optimization techniques, because the aim is to explain the fundamental concepts of videogame programming with Amiga, in the clearest way possible.
Often the dual playfield mode is used: you have two overlapping screens. On the lower one you draw the scrolling background, using hardware scrolling. On the upper screen you draw the sprites, with double buffering. Obviously the background of the upper screen is transparent. However, this technique would require 8 bitplanes in total, 4 for each screen. It could only be used with Amigas equipped with an AGA chipset.

Referring to the following figure, we have an image of the entire game level, several screens long. The rectangle highlighted in blue represents the camera, which has the same size as the screen, and shows a part of the level. By moving the camera to the right, we get the level to scroll. To display the part shown by the camera on the screen, we need to blit the shown portion of the level on the screen.

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/blitter_scrolling1.png)

We saw in episode 11 that we don't have enough memory to store the entire level as a single image. To overcome this problem we used a tilemap to represent the level.

So how do we achieve scrolling using tilemap?

Imagine we have an area the size of two screens, over which the camera can scroll. Refer to scenario A in the figure below. We scroll the camera one pixel at a time to the right, as in scenario B. When the camera reaches an x-position that is a multiple of 16, we draw two columns of tiles at the left and right ends of the camera, taking the tiles from the tilemap (scenario C).
We continue scrolling and repeat the same steps (scenario D). When the camera reaches the edge of the background (scenario E), we notice that the left and right parts of the background have the same content. We can then reposition the camera to the initial position (scenario F) without changing the image shown. At this point we can start over again.
In this way we can scroll a tilemap of arbitrary length, using only a surface equal to twice the screen.

Obviously, to display the portion of the background shown by the camera we use the Blitter.

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/blitter_scrolling2.png)

## Inizializzazione del background
Adesso è venuto il momento di mettere in pratica le nozioni teoriche viste in precedenza.
Per il programma di esempio riusiamo in parte il codice sorgente della parte 11.

Abbiamo bisogno di allocare memoria per la superficie del background, larga 2 volte la larghezza del display + 2*16 pixel per le due colonne di tile ai bordi. Utilizziamo il segmento BSS_C che può contenere soltanto dati con valore zero, allocati nella memoria CHIP. Definiamo anche delle costanti per le dimensioni di questa superficie. Definiamo anche la variabile map_ptr che contiene l'indice della prossima colonna della tilemap da disegnare.

```m68k
;******************************************************************************************************************************************************
; Constants
;******************************************************************************************************************************************************
...
BGND_WIDTH         EQU 2*DISPLAY_WIDTH+2*16
BGND_HEIGHT        EQU 192
BGND_PLANE_SIZE    EQU BGND_HEIGHT*(BGND_WIDTH/8)
BGND_ROW_SIZE      EQU (BGND_WIDTH/8)

...

;*******************************************************************************************************************************************************
; Variables
;*******************************************************************************************************************************************************
...
map_ptr       dc.w       0

;*******************************************************************************************************************************************************
; BSS DATA
; Section containing zero-valued data.
;*******************************************************************************************************************************************************

              SECTION    bss_data,BSS_C
              
              ....
bgnd_surface  ds.b       (BGND_PLANE_SIZE*N_PLANES)                               ; invisible surface used for scrolling background
```

## Disegno dello sfondo mediante Blitter

## Vertical Blank

## Scorrimento dello sfondo

## Nascondere i primi 16 pixel per eliminare il disturbo

## Double buffering
