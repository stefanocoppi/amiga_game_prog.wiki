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
Let's convert the PNG image of the tileset to raw format and extract the palette using the amigeconv tool.

Let's include the two files in a CHIP memory segment:

```m68k
         SECTION    graphics_data,DATA_C                         ; segment loaded in CHIP RAM

tileset  incbin     "gfx/rtype_tileset.raw"                      ; 320x304, 16 colors
palette  incbin     "gfx/rtype_tileset.pal"
```

To create the tilemap file, we rename the `*.txm` file to `rtype_tilemap.i`. Then we open this file with Visual Studio Code.
We add the `dc.w` directive at the beginning of each line, so that we can then include this file in the Assembly source.

```m68k
  dc.w 1,2,....
  dc.w 1,3,4,....
  ....
```
We save the file and include it in our source, at the end of the section reserved for variables:

```m68k
;*******************************************************************************************************************************************************
; Variables
;*******************************************************************************************************************************************************
...

tilemap  include    "gfx/rtype_tilemap.i"
```

## Drawing a tile
To draw a tile we need the following information as input:
* tile index (in the tilemap)
* x,y coordinates of the point on the screen where to draw it (x must be a multiple of 16)

The routine is an evolution of the one created in part 10.
First we calculate the memory address where to copy the tile. At the base address of the screen we must add the x and y offsets. The offset_y is obtained by multiplying the y by the size in bytes of the screen (DISPLAY_ROW_SIZE). The offset_x is obtained by dividing the x by 8 (for efficiency reasons we use a right shift of 3).

We need to calculate the row and column of the tile in the tileset. By dividing the tile index by the number of columns in the tileset (TILESET_COLS), we get the row in the quotient and the remainder is the column of the tile.

To get the x,y coordinates of the tile in the tileset, just multiply the row and column by 16.

We then need to calculate the source address of the tile to be copied to the screen. To the base address of the tileset we need to add the x and y offsets.
```
offset_x = x / 8
offset_y = y * TILESET_ROW_SIZE 
```

At this point we set the Blitter registers and perform a loop to copy all 4 planes of the image.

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
         move.w     d0,d1                                        ; the remainder indicates the tile column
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

In the main we can call this routine, right after `init_bplpointers`. We draw the tiles of index 7,8 side by side.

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

On the screen we will have the following output:

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/part11_output1.png)


## Drawing a column of tiles

Now we need to write a routine that draws a column of tiles, starting from the top.

The input parameters are as follows:
1. column of the map to draw
2. x position of the screen where to draw the tiles (must be a multiple of 16)

The routine calls draw_tile in a loop. At each iteration the y position is incremented and the next line of the tilemap is read.

```m68k
;*******************************************************************************************************************************************************
; Draw a column of 12 tiles.
;
; parameters:
; d0.w - map column
; d2.w - x position (multiple of 16)
;*******************************************************************************************************************************************************
draw_tile_column: 
         movem.l    d0-a6,-(sp)
        
         ; calculates the tilemap address from which to read the tile index
         lea        tilemap,a0
         lsl.w      #1,d0                                        ; offset_x = map_column * 2
         ext.l      d0
         add.l      d0,a0
         
         moveq      #12-1,d7
         move.w     #0,d3                                        ; y position
.loop:
         move.w     (a0),d0                                      ; tile index
         bsr        draw_tile
         add.w      #TILE_HEIGHT,d3                              ; increment y position
         add.l      #TILEMAP_ROW_SIZE,a0                         ; move to the next row of the tilemap
         dbra       d7,.loop

         movem.l    (sp)+,d0-a6
         rts
```

To test this routine, add the following code in `main`, after `init_bplpointers`:

```m68k
main:
         bsr        init
         bsr        load_palette
         bsr        init_bplpointers
        
         move.w     #107,d0                                      ; map column to draw
         move.w     #16,d2                                       ; x position (multiplo di 16)
         bsr        draw_tile_column
```

The result is shown in the following figure:

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/part11_output2.png)

## Let's fill the screen with tiles

Now let's try reusing the `draw_tile_column` routine to fill the entire screen.
We write a routine called `fill_screen_with_tiles` that takes as input the column of the map from which to start drawing the tiles.
The routine calls in a loop the `draw_tile_column`. After each iteration the column of the map to draw and the x position are incremented.

```m68k
;*******************************************************************************************************************************************************
; Fills the screen with tiles.
;
; parameters:
; d0.w - map column from which to start drawing tiles
;*******************************************************************************************************************************************************
fill_screen_with_tiles:
         movem.l    d0-a6,-(sp)

         moveq      #20-1,d7
         move.w     #0,d2                                        ; position x
.loop    bsr        draw_tile_column
         add.w      #1,d0                                        ; increment map column
         add.w      #16,d2                                       ; increase position x
         dbra       d7,.loop

         movem.l    (sp)+,d0-a6
         rts
```

To test this routine, add the following statements to main:

```m68k
main:
         bsr        init
         bsr        load_palette
         bsr        init_bplpointers
       
         move.w     #196,d0                                      ; map column to start drawing from
         bsr        fill_screen_with_tiles
```

The result of running this routine is a screen that reproduces a piece of the R-Type level 1 map, shown in the following figure. As you can see, we are starting to visualize something interesting and that looks more and more like a video game!

You can find the complete source code [here](https://github.com/stefanocoppi/amiga_game_prog/blob/master/src/part11/part11.s).

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/part11_output3.png)