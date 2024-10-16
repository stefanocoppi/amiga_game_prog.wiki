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

## Background initialization
Now it's time to put into practice the theoretical notions seen previously.
For the example program we reuse part of the source code from part 11.

We need to allocate memory for the background surface, 2 times the width of the display + 2*16 pixels for the two columns of tiles at the edges. We use the BSS_C segment that can only contain zero-value data, allocated in CHIP memory. We also define constants for the dimensions of this surface. We also define the `map_ptr` variable that contains the index of the next column of the tilemap to be drawn.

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

The background surface must be initialized with the first portion of the tilemap. To do this, we create the `init_background` routine that reuses the `draw_tile_column` routine seen in part 11, with some slight modifications to adapt it to draw on the background surface.

We first draw the part that will be visible in the camera, composed of 20 columns 16 pixels wide each, for a total of 320 pixels.

Then we draw the column to the right of the camera, which contains the part of the map that will become visible during the scroll and we repeat the same column to the left of the camera, invisible, but which will serve to obtain the same content in the two parts of the background surface, as seen in scenario D and E of the previous figure.

Below is the code:

```m68k
;*******************************************************************************************************************************************************
; Initializes the background, copying the initial part of the level map.
;
; parameters:
; d0.w - map column from which to start drawing tiles
;*******************************************************************************************************************************************************
init_background:
              movem.l    d0-a6,-(sp)

; initializes the part that will be visible in the display window
              lea        bgnd_surface,a1
              moveq      #20-1,d7
              move.w     #16,d2                                                   ; position x
.loop         bsr        draw_tile_column
              add.w      #1,d0                                                    ; increment map column
              add.w      #1,map_ptr
              add.w      #16,d2                                                   ; increase position x
              dbra       d7,.loop

; draws the column to the left of the display window
              add.w      #1,d0                                                    ; map column
              add.w      #1,map_ptr
              move.w     #0,d2                                                    ; x position
              lea        bgnd_surface,a1
              bsr        draw_tile_column

; draws the column to the right of the display window
              move.w     #DISPLAY_WIDTH+16,d2                                     ; x position
              lea        bgnd_surface,a1
              bsr        draw_tile_column

              movem.l    (sp)+,d0-a6
              rts
```

The `init_background` routine uses the `draw_tile_column` routine to draw a column of tiles. The latter uses the `draw_tile` routine to draw a tile. Compared to the version seen in part 11, now `draw_tile` must draw not directly on the visible screen, but on a surface in memory, called `bgnd_surface` and having a width greater than that of the visible screen. It is necessary to make some changes to adapt it to draw on this surface:
* in the calculation of the source address, we must use `BGND_ROW_SIZE`, or the size in bytes of a background row to calculate the y offset.
* the module of the D channel becomes the following: `(BGND_WIDTH-TILE_WIDTH)/8`
* to advance to the next plane, we must add `BGND_PLANE_SIZE` to `a1`

The updated code is the following:

```m68k
;*******************************************************************************************************************************************************
; Draws a 16x16 pixel tile using Blitter.
;
; parameters:
; d0.w - tile index
; d2.w - x position of the screen where the tile will be drawn
; d3.w - y position of the screen where the tile will be drawn
; a1   - address of draw surface 
;*******************************************************************************************************************************************************
draw_tile:
              movem.l    d0-a6,-(sp)                                              ; copy registers into the stack

; calculates the destination address where to draw the tile
              mulu       #BGND_ROW_SIZE,d3                                        ; y_offset = y * BGND_ROW_SIZE
              lsr.w      #3,d2                                                    ; x_offset = x / 8
              ext.l      d2
              add.l      d3,a1                                                    ; sums offsets to a1
              add.l      d2,a1

; calculates row and column of tile in tileset starting from index
              ext.l      d0                                                       ; extend d0 to a longword because the destination operand if divu must be long
              divu       #TILESET_COLS,d0                              
              swap       d0
              move.w     d0,d1                                                    ; the rest indicates the tile column
              swap       d0                                                       ; the quotient indicates the tile row

; calculates the x,y coordinates of the tile in the tileset
              lsl.w      #4,d0                                                    ; y = row * 16
              lsl.w      #4,d1                                                    ; x = column * 16
         
; calculates the offset to add to a0 to get the address of the source image
              mulu       #TILESET_ROW_SIZE,d0                                     ; offset_y = y * TILESET_ROW_SIZE
              lsr.w      #3,d1                                                    ; offset_x = x / 8
              ext.l      d1

              lea        tileset,a0                                               ; source image address
              add.l      d0,a0                                                    ; add y_offset
              add.l      d1,a0                                                    ; add x_offset

              moveq      #N_PLANES-1,d7
         
              bsr        wait_blitter
              move.w     #$ffff,BLTAFWM(a5)                                       ; don't use mask
              move.w     #$ffff,BLTALWM(a5)
              move.w     #$09f0,BLTCON0(a5)                                       ; enable channels A,D
                                                                                     ; logical function = $f0, D = A
              move.w     #0,BLTCON1(a5)
              move.w     #(TILESET_WIDTH-TILE_WIDTH)/8,BLTAMOD(a5)                ; A channel modulus
              move.w     #(BGND_WIDTH-TILE_WIDTH)/8,BLTDMOD(a5)                   ; D channel modulus
.loop:
              bsr        wait_blitter
              move.l     a0,BLTAPT(a5)                                            ; source address
              move.l     a1,BLTDPT(a5)                                            ; destination address
              move.w     #64*16+1,BLTSIZE(a5)                                     ; blit size: 16 rows for 1 word
              add.l      #TILESET_PLANE_SIZE,a0                                   ; advances to the next plane
              add.l      #BGND_PLANE_SIZE,a1
              dbra       d7,.loop
              bsr        wait_blitter

              movem.l    (sp)+,d0-a6                                              ; restore registers values from the stack
              rts
```

## Disegno dello sfondo mediante Blitter

## Vertical Blank

## Scorrimento dello sfondo

## Nascondere i primi 16 pixel per eliminare il disturbo

## Double buffering
