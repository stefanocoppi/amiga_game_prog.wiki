The image below represents the map of the first level of R-Type.

![](https://user-images.githubusercontent.com/4105671/154448630-652a392b-a325-4c42-9251-64dbc5a2f8e6.png)

The whole level is 4288x192 pixels in 16 colors. If we load it entirely into memory, it takes up 411648 bytes, or almost the entire memory of an Amiga 500.

How can we reduce the memory footprint for this layer?

The idea is to divide the entire level into 16 x 16 pixel blocks, called **tiles**. We assign a unique index to each block. This way we can create a map consisting only of block indices. The image below shows such a map.

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/tilemap.png)

This map will be represented by a 268 x 12 matrix. Assuming we use 1 byte to represent the tile indices, the map will take up 3216 bytes. In addition to the tilemap, we also need to store all the tiles. The image below shows the tileset.

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/tileset.png)

A 16x16 4-bitplane tile takes up 128 bytes. Assuming we use 256 tiles, we will need 256*128 = 32768 bytes. The total memory footprint will be 32768 bytes for the tileset plus 3216 bytes for the map, for a total of 35984 bytes, versus 411648 bytes needed to store the entire bitmap of the level. This approach works because you reuse the same blocks multiple times to create the level map. If, by some absurd chance, we had all blocks that did not repeat, the tileset would take up as much space as the initial image of the level.

## Tilemap creation
How can I create a tilemap? We can use Pro Motion NG. Let's see how to do it, step by step.

First, let's load the [image](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/level1.png) of the entire RType layer.

From the "Tile Mapping" menu, select the "Turn Project into Tile Maps..." item, as shown in the figure below.

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/tilemap_creation01.png)

In the window that appears, "Tile Mapping Settings", you can set the dimensions of a tile. We leave the default dimensions, 16 x 16 pixels. Instead, we set the tile color 0 with the color 0 of the palette.

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/tilemap_creation02.png)

The result of the creation is shown in the image below. The tileset is shown in the upper part. While the tilemap is shown in the central part.

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/tilemap_creation03.png)

From the "Tile Mapping" menu, select the "Optimize" item to optimize the map creation, eliminating duplicate tiles etc...

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/tilemap_creation04.png)

From the "Tile Mapping" menu, select the "Export All" item to export tilesets and tilemaps. The window shown below will appear. In this window we can set the number of columns of the tileset. In this case we leave the default value, 20. Instead, we change the "Tile Map File Type" setting it to "TXM- Text Tile Map", or a text format separated by commas. We can select the directory in which to save the files and the name.
By pressing the "Export" button we will obtain the files, which will be the following:
* PNG image containing the tileset
* csv file containing the tilemap

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/tilemap_creation06.png)

## Import tilesets and tilemaps into our program
Convertiamo l'immagine PNG del tileset nel formato raw ed estraiamo la palette usando il tool amigeconv.

Includiamo in un segmento di memoria CHIP i due file:

```m68k
         SECTION    graphics_data,DATA_C                         ; segment loaded in CHIP RAM

tileset  incbin     "gfx/rtype_tileset.raw"                      ; 320x304, 16 colors
palette  incbin     "gfx/rtype_tileset.pal"
```

## Drawing a tile
Per disegnare un tile abbiamo bisogno delle seguenti informazioni in input:
* indice del tile (nella tilemap)
* coordinate x,y del punto dello schermo in cui disegnarlo (x deve essere multiplo di 16)

La routine è un'evoluzione di quella creata nella parte 10.
Innanzitutto calcoliamo l'indirizzo di memoria dove copiare il tile. All'indirizzo base dello schermo, screen, dobbiamo sommare gli offset x ed y. L'offset_y si ottiene moltiplicando la y per le dimensioni in byte dello schermo (DISPLAY_ROW_SIZE). L'offset_x si ottiene dividendo la x per 8 (per questioni di efficienza usiamo uno shift a destra di 3).

Dobbiamo calcolare la riga e colonna del tile nel tileset. Dividendo l'indice del tile per il numero di colonne nel tileset(TILESET_COLS), otteniamo nel quoziente la riga mentre il resto rappresenta la colonna del tile.

Per ottenere le coordinate x,y del tile nel tileset, basta moltiplicare per 16 riga e colonna.

Dobbiamo quindi calcolare l'indirizzo sorgente del tile da copiare sullo schermo. All'indirizzo base del tileset dobbiamo sommare gli offset x e y.
```
offset_x = x / 8
offset_y = y * TILESET_ROW_SIZE 
```

A questo punto impostiamo i registri del Blitter ed eseguiamo un loop per copiare tutti i 4 planes dell'immagine.


```m68k
;*********************************************************************************************************************************
; Draw a 16x16 pixel tile using Blitter.
;
; parameters:
; d0.w - tile index
; d2.w - x position of the screen where the tile will be drawn
; d3.w - y position of the screen where the tile will be drawn
;*********************************************************************************************************************************
draw_tile:
         movem.l    d0-a6,-(sp)                                  ; copy registers into the stack

         ; calculates the screen address where to draw the tile
         mulu       #DISPLAY_ROW_SIZE,d3                         ; y_offset = y * DISPLAY_ROW_SIZE
         lsr.w      #3,d2                                        ; x_offset = x / 8
         ext.l      d2
         lea        screen,a1
         add.l      d3,a1                                        ; sums offsets to a1
         add.l      d2,a1

         ; calculates row and column of tile in tileset starting from index
         ext.l      d0                                           ; extend d0 to a longword because the destination operand if divu must be long
         divu       #TILESET_COLS,d0                              
         swap       d0
         move.w     d0,d1                                        ; the rest indicates the tile column
         swap       d0                                           ; the quotient indicates the tile row
         
         ; calculates the x,y coordinates of the tile in the tileset
         lsl.w      #4,d0                                        ; y = row * 16
         lsl.w      #4,d1                                        ; x = column * 16
         
         ; calculate the offset to add to a0 to get the address of the source image
         mulu       #TILESET_ROW_SIZE,d0                         ; offset_y = y * TILESET_ROW_SIZE
         lsr.w      #3,d1                                        ; offset_x = x / 8
         ext.l      d1

         lea        tileset,a0                                   ; source image address
         add.l      d0,a0                                        ; add y_offset
         add.l      d1,a0                                        ; add x_offset

         moveq      #N_PLANES-1,d7
         
         bsr        wait_blitter
         move.w     #$ffff,BLTAFWM(a5)                           ; don't use mask
         move.w     #$ffff,BLTALWM(a5)
         move.w     #$09f0,BLTCON0(a5)                           ; enable channels A,D
                                                                 ; logical function = $f0, D = A
         move.w     #0,BLTCON1(a5)
         move.w     #(TILESET_WIDTH-TILE_WIDTH)/8,BLTAMOD(a5)    ; A channel modulus
         move.w     #(DISPLAY_WIDTH-TILE_WIDTH)/8,BLTDMOD(a5)    ; D channel modulus
.loop:
         bsr        wait_blitter
         move.l     a0,BLTAPT(a5)                                ; source address
         move.l     a1,BLTDPT(a5)                                ; destination address
         move.w     #64*16+1,BLTSIZE(a5)                         ; blit size: 16 rows for 1 word
         add.l      #TILESET_PLANE_SIZE,a0                       ; advances to the next plane
         add.l      #DISPLAY_PLANE_SIZE,a1
         dbra       d7,.loop
         bsr        wait_blitter

         movem.l    (sp)+,d0-a6                                  ; restore registers values from the stack
         rts
```

Nel main possiamo richiamare questa routine, subito dopo `init_bplpointers`. Disegniamo affiancati i tile di indice 7,8.

```m68k
main:
         bsr        init
         bsr        load_palette
         bsr        init_bplpointers
         move.w     #0,d2                                        ; x position
         move.w     #256-16,d3                                   ; y position
         move.w     #7,d0                                        ; tile index
         bsr        draw_tile
         add.w      #16,d2
         move.w     #8,d0
         bsr        draw_tile
```

A schermo avremo il seguente output:

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/part11_output1.png)


## Drawing a column of tiles

## Let's fill the screen with tiles
