## Blitter-based scrolling
The video game we are creating, a clone of the famous shoot'em up R-Type, requires the background to scroll to the left.

The scrolling technique we want to use is based on Blitter. The reason is that the code is simpler when you combine scrolling with sprite drawing. In fact, since we completely redraw the background at each frame, we can simply draw the sprites over the background without worrying about restoring the background. Also, managing hardware scrolling together with double buffering is very complex. In this tutorial we will not use advanced optimization techniques, because the aim is to explain the fundamental concepts of videogame programming with Amiga, in the clearest way possible.
Often the dual playfield mode is used: you have two overlapping screens. On the lower one you draw the scrolling background, using hardware scrolling. On the upper screen you draw the sprites, with double buffering. Obviously the background of the upper screen is transparent. However, this technique would require 8 bitplanes in total, 4 for each screen. It could only be used with Amigas equipped with an AGA chipset.

Now let's see how Blitter-based scrolling works.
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

## Background Drawing Using Blitter

Now we need to create a routine that allows us to implement the camera seen in the previous figure, that is, one that can display a portion of the background surface, where we have drawn a part of the tilemap that represents the game level.
We call this routine `draw_background` and it takes as parameters:
* x coordinate of the camera in the background surface
* address of the buffer in which to draw

The routine uses the Blitter to copy a rectangular window of dimensions `(VIEWPORT_WIDTH+16) * VIEWPORT_HEIGHT` from the background surface to the screen.

Since the x coordinate can be any and not necessarily a multiple of 16, we need to use the shift of the Blitter channel A.

We calculate the source address to which the channel A should point as seen in part 11, that is, by adding a horizontal offset to the base address of `bgnd_surface`. The vertical offset is zero because we always start from y=0. The horizontal offset is obtained by dividing x by 8 and rounding to an even address.

To calculate the shift value, we select the first 4 bits of x using a mask, which represent the shift value `S`.
Since we want to make a shift to the left, we must first initialize the shift value to the maximum and then decrement it.
To do this, we calculate the shift value as `15-S`. This value must be placed in the 4 most significant bits of the `BLTCON0` register. To position it correctly we need to perform 2 shifts of 8 and 4 positions to the left, for a total of 12.

For the rest the routine makes a copy from channel A to channel D via Blitter. Pay attention to the values ​​of the modules, otherwise you will see a corrupted image.

```m68k
;******************************************************************************************************************************************************
; Draw the background, copying it from background_surface via Blitter.
;
; parameters:
;
; d0.w - x position of the part of background to draw
; a1   - buffer where to draw
;******************************************************************************************************************************************************
draw_background:
              movem.l    d0-a6,-(sp)

              moveq      #N_PLANES-1,d7
              lea        bgnd_surface,a0
              move.w     d0,d2
              asr.w      #3,d0                                                    ; offset_x = x/8
              and.w      #$fffe,d0                                                ; rounds to even addresses
              ext.l      d0
              add.l      d0,a0                                                    ; address of image to copy
              and.w      #$000f,d2                                                ; selects the first 4 bits, which correspond to the shift
              move.w     #$f,d3
              sub.w      d2,d3
              lsl.w      #8,d3                                                    ; moves the 4 shift bits to the position they occupy in BLTCON0
              lsl.w      #4,d3
              or.w       #$09f0,d3                                                ; inserts the 4 bits into the value to be assigned to BLTCON0
.planeloop:
              bsr        wait_blitter
              move.l     a0,BLTAPT(a5)                                            ; channel A points to background surface
              move.l     a1,BLTDPT(a5)                                            ; channel D points to draw buffer
              move.w     #$ffff,BLTAFWM(a5)                                       ; no first word mask
              move.w     #$0000,BLTALWM(a5)                                       ; masks last word
              move.w     d3,BLTCON0(a5)                                            
              move.w     #0,BLTCON1(a5)
              move.w     #(BGND_WIDTH-VIEWPORT_WIDTH-16)/8,BLTAMOD(a5) 
              move.w     #(DISPLAY_WIDTH-VIEWPORT_WIDTH-16)/8,BLTDMOD(a5)
              move.w     #VIEWPORT_HEIGHT<<6+(VIEWPORT_WIDTH/16)+1,BLTSIZE(a5)
              move.l     a0,d0
              add.l      #BGND_PLANE_SIZE,d0                                      ; points a0 to the next plane
              move.l     d0,a0
              move.l     a1,d0
              add.l      #DISPLAY_PLANE_SIZE,d0                                   ; points a1 to the next plane
              move.l     d0,a1
              dbra       d7,.planeloop

              movem.l    (sp)+,d0-a6
              rts
```

## Vertical Blank

In un precedente episodio abbiamo visto che il pennello elettronico forma l'immagine video per linee, partendo dall'alto. Una scansione completa impiega 1/50 di secondo nel formato europeo PAL.
Quando il pennello elettronico raggiunge la parte finale dello schermo, il fascio di elettroni viene spento e si riposiziona in alto. Questo istante viene definito vertical blanking, dato che appunto il fascio di elettroni viene spento (blank).
Possiamo utilizzare questo segnale per temporizzare il nostro videogioco, infatti il vertical blank avviene ogni 1/50 di secondo.
Iniziamo a scrivere una routine che attende che il pennello elettronico raggiunga una data linea.
La posizione del pennello elettronico viene riportata nei bit 8-16 del registro VPOSR. Usiamo l'and con la maschera $1ff00 per selezionare solo i bit 8-16.
Il valore della linea da aspettare viene shiftato a sinistra di 8 per allinearlo con i bit 8-16 di VPOSR. Quindi viene fatto un confronto e si ripete il loop finché il confronto non è zero.

La routine wait_vblank, che aspetta il vertical blank, utilizza la wait_vline.

```m68k
;*******************************************************************************************************************************************************
; Waits for the electronic beam to reach a given line.
;
; parameters:
; d2.l - line
;*******************************************************************************************************************************************************
wait_vline:
              movem.l    d0-a6,-(sp)                                              ; copy registers into the stack

              lsl.l      #8,d2
              move.l     #$1ff00,d1
wait:
              move.l     VPOSR(a5),d0
              and.l      d1,d0
              cmp.l      d2,d0
              bne.s      wait

              movem.l    (sp)+,d0-a6                                              ; restore registers values from the stack
              rts


;*******************************************************************************************************************************************************
; Waits for the vertical blank
;*******************************************************************************************************************************************************
wait_vblank:
              movem.l    d0-a6,-(sp)                                              ; copy registers into the stack
              move.l     #304,d2                                                  ; line to wait: 304
              bsr        wait_vline
              movem.l    (sp)+,d0-a6                                              ; restore registers values from the stack
              rts
```

La wait_vblank va richiamata nel main loop, in modo che ogni iterazione del loop avvenga ogni 1/50 di secondo.

## Scorrimento dello sfondo

Per fare scorrere verso destra la telecamera, creiamo la routine `scroll_background`. Questa,per prima cosa, disegna lo sfondo inquadrato dalla telecamera, usando la routine `draw_background ` vista in precedenza.

Ogni 16 pixel disegna due colonne di nuovi tile, ai lati non visibili della telecamera. Si incrementa di 16 la posizione della telecamera e si incrementa il puntatore alla tilemap. Se si è giunti al termine della tilemap, la routine ritorna immediatamente in modo da bloccare lo scroll.

Se la telecamera ha raggiunto l'estremità del background, si riposiziona all'inizio. Altrimenti si incrementa la posizione x della camera.

La costante SCROLL_SPEED definisce la velocità di movimento della telecamera in pixel / 50esimo di secondo.

```m68k

;*******************************************************************************************************************************************************
; Scrolls the background to the left.
;*******************************************************************************************************************************************************
scroll_background:
              movem.l    d0-a6,-(sp)

              move.w     bgnd_x,d0                                                ; x position of the part of background to draw
              move.l     draw_buffer,a1                                           ; buffer where to draw                                                  
              bsr        draw_background

              ext.l      d0                                                       ; every 16 pixels draws a new column
              divu       #16,d0
              swap       d0
              tst.w      d0                                                       ; remainder of bgnd_x/16 is zero?
              beq        .draw_new_column
              bra        .check_bgnd_end
.draw_new_column:
              add.w      #16,camera_x
              add.w      #1,map_ptr
              cmp.w      #269,map_ptr                                             ; end of map?
              bge        .return

              move.w     map_ptr,d0                                               ; map column
              move.w     bgnd_x,d2                                                ; x position = bgnd_x - 16
              sub.w      #16,d2
              lea        bgnd_surface,a1
              bsr        draw_tile_column                                         ; draws the column to the left of the viewport

              move.w     bgnd_x,d2                                                ; x position = bgnd_x + VIEWPORT_WIDTH
              add.w      #VIEWPORT_WIDTH,d2 
              lea        bgnd_surface,a1
              bsr        draw_tile_column                                         ; draws the column to the right of the viewport
.check_bgnd_end:
              cmp.w      #16+VIEWPORT_WIDTH,bgnd_x                                ; end of background surface?
              ble        .incr_x
              move.w     #SCROLL_SPEED,bgnd_x                                     ; resets x position of the part of background to draw
              bra        .return
.incr_x       add.w      #SCROLL_SPEED,bgnd_x                                     ; increases x position of the part of background to draw

.return       movem.l    (sp)+,d0-a6
              rts
```

## Nascondere i primi 16 pixel per eliminare il disturbo
Se provate ad eseguire adesso il programma, noterete che all'estremità sinistra dello schermo appaiono dei pixel neri che vanno avanti ed indietro. Sono dovuti allo shift che facciamo per lo scrolling. Per evitare di visualizzare questa parte, possiamo spostare 16 pixel in avanti l'inizio della display window, agendo sul registro `DIWSTRT`, come mostrato di seguito:

```m68k
copperlist:  
; Let's start the display window 16 pixels after the default value, to cover the noise caused by shift during scrolling
              dc.w       DIWSTRT,$2c91                                            ; display window start at ($91,$2c)
```

## Double buffering

Se apportiamo modifiche allo schermo mentre il pennello elettronico lo sta disegnando, si vedono dei disturbi all'immagine.
Per evitarli è stata inventata la tecnica del double buffering. 

Per implementarla, creiamo 2 buffer video, nel segmento dei dati azzerati, in CHIP RAM.
Definiamo due puntatori ai buffer video, chiamati `view_buffer `e `draw_buffer`.
Per tutte le operazioni di disegno usiamo il `draw_buffer`, che non è visibile. Il `view_buffer `invece è visibile, infatti i bitplane pointers punteranno ad esso.
Ad ogni vertical blank richiameremo la routine `swap_buffers`, che scambierà i due puntatori draw_buffer e view_buffer, provocando la visualizzazione del draw_buffer. I bitplanes pointers vengono fatti puntare a view_buffer.


```m68k

;*******************************************************************************************************************************************************
; Variables
;*******************************************************************************************************************************************************

view_buffer   dc.l       dbuffer1                                                 ; buffer displayed on screen
draw_buffer   dc.l       dbuffer2                                                 ; drawing buffer (not visible)


;*******************************************************************************************************************************************************
; BSS DATA
; Section containing zero-valued data.
;*******************************************************************************************************************************************************
              SECTION    bss_data,BSS_C

dbuffer1      ds.b       (DISPLAY_PLANE_SIZE*N_PLANES)                            ; display buffers used for double buffering
dbuffer2      ds.b       (DISPLAY_PLANE_SIZE*N_PLANES)  


;*******************************************************************************************************************************************************
; Swaps video buffers, causing draw_buffer to be displayed.
;*******************************************************************************************************************************************************
swap_buffers:
              movem.l    d0-a6,-(sp)                                              ; copy registers into the stack

              move.l     draw_buffer,d0                                           ; swaps the values ​​of draw_buffer and view_buffer
              move.l     view_buffer,draw_buffer
              move.l     d0,view_buffer
              lea        bplpointers,a1                                           ; sets the bitplane pointers to the view_buffer 
              moveq      #N_PLANES-1,d1                                            
.loop:
              move.w     d0,6(a1)                                                 ; copies low word
              swap       d0                                                       ; swaps low and high word of d0
              move.w     d0,2(a1)                                                 ; copies high word
              swap       d0                                                       ; resets d0 to the initial condition
              add.l      #DISPLAY_PLANE_SIZE,d0                                   ; points to the next bitplane
              add.l      #8,a1                                                    ; points to next bplpointer
              dbra       d1,.loop                                                 ; repeats the loop for all planes

              movem.l    (sp)+,d0-a6                                              ; restore registers values from the stack
              rts

```

## Conclusioni

Potete trovare il codice sorgente completo qui.
Eseguendo il programma che abbiamo creato, otterrete lo scorrimento dell'intero livello 1 di R-Type. Potete regolare la velocità di scorrimento agendo sulla costante `SCROLL_SPEED`.



