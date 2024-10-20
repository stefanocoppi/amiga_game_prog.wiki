## Need to use Blitter Objects (Bobs)

2D video games make extensive use of animated characters, called in jargon [**"Sprite"**](https://en.wikipedia.org/wiki/Sprite_(computer_graphics)).
The Amiga hardware provides the ability to manage up to 8 sprites per scan line.
However, these sprites can only have 4 colors and be a maximum of 16 pixels wide. If you want to use 16 colors, you must use two "attached" sprites and therefore the number of sprites per line drops to 4.
Given all these limitations, it is not possible to use only hardware sprites to make a video game.
Then there is the possibility of drawing sprites using the Blitter. In jargon these sprites are called **"Bobs"** or Blitter OBjects.
Below we will see how to draw a Bob.

## Mask

A basic requirement of a sprite is that it must have a transparent background.
How do we indicate the solid and transparent parts of a sprite image?

We use the concept of **mask**. This is a 1-bitplane image, where the transparent parts are set to zero, while the solid parts are set to one. The image below shows a sprite and its mask.

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/sprite_mask2.png)

It is possible to automatically generate the mask from the color image of the sprite. Using the `amigeconv` tool we need to type the following command:

```
amigeconv -f bitplane -m -d 1 image.png image.mask
```

The `image.mask` file will contain the mask, in raw format.

## Configuring Blitter Channels and Logic Function

How do we use the mask with the Blitter?

We need to configure the Blitter DMA channels as follows:
* channel A: mask
* channel B: Bob image
* channel C: background
* channel D: background

At this point we need a logic function that implements the following logic:
* we read each pixel of the mask
* if the pixel is 1 then we copy the pixel of the Bob image (channel B) to D
* if the pixel is 0 then we copy the corresponding pixel of the background (channel C) to D

The value to insert in bits 0-7 of BLTCON0 is equal to `$CA`.
I will avoid the theoretical demonstration of how to get this value.

## Shifting and masking the last word

In part 12 we saw that, to copy an image with the Blitter in an x ​​position that is not a multiple of 16, we need to use the shift register. This explains why we used the A, B channels for the mask and the image, since only these two channels have the shifter.

When we perform a shift to the right, the bits that enter from the left are set to zero for the first word, while those that exit from the previous word enter in the next one. The bits that exit to the right of the last word would instead end up in the first word of the next line. But this behavior is not wanted, because it alters the image. 

To avoid altering the sprite image during the shift, we must add 16 zeroed pixels after each line of the image. This empty space will accommodate the bits that exit from the shift of the last word and therefore the image will remain intact. Some graphics export tools are able to add this strip of 16 zeroed pixels to the image. However, adding the empty strip increases the size of the sprite images.

Is there a way to avoid the increase in size?

If we increase the width of the Blitter window by 1 word, we will get those 16 pixels that are needed at the end of the line to accommodate the bits moved by the shift, without increasing the size of the image file. What will those 16 extra pixels read by the Blitter contain? They will contain the first 16 pixels of the next line, instead we want them to be zeroed out. Let's remember that the Blitter allows us to mask the first and last word of the A channel. In this case we must set the mask of the last word to $0000, so that the 16 added pixels are zeroed out. This way these 16 additional pixels can accommodate the bits moved by the shift. The following image exemplifies the previous explanation.

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/blitter_shift.drawio2.png)

## Bob Drawing

Now we can try to draw a Bob over the scrolling background seen in part 12. We will reuse the code of part 12.

As an image we use the R-Type player's spaceship, shown in the following figure. Actually this image contains 3 animation frames of the ship, respectively: movement up, normal, movement down. An image containing the various animation frames of a sprite is called in jargon **spritesheet**.
Please note that the ship spritesheet must use the same palette as the previously created tileset.

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/ship.png)

First we export the raw file and the mask using the amigeconv tool:

```
amigeconv -f bitplane -d 4 ship.png ship.raw
amigeconv -f bitplane -m -d 1 ship.png ship.mask
```

Now we load the two images into the chip ram segment:

```m68k
;*****************************************************************************************************************
; Graphics data
;*****************************************************************************************************************

           SECTION    graphics_data,DATA_C       ; segment loaded in CHIP RAM

tileset    incbin     "gfx/rtype_tileset.raw"    ; 320x304, 16 colors
palette    incbin     "gfx/rtype.pal"

ship_gfx   incbin     "gfx/ship.raw"             ; ship spritesheet 96x30, 3 cols x 1 row, frame size: 32 x 30
ship_mask  incbin     "gfx/ship.mask"
```

To draw the Bob we create a new routine, called `draw_bob`. We try to make it as generic as possible, because we will use it very often. Below is the commented source code of this routine.

```m68k
;*****************************************************************************************************************************************
; Draws a Bob using the blitter.
;
; parameters:
; a0   - Bob's image address
; a1   - Bob's mask address
; a2   - destination video buffer address
; d0.w - x-coordinate of Bob in px
; d1.w - y-coordinate of Bob in px
; d2.w - bob width in px
; d3.w - bob height in px
; d4.w - spritesheet column of the bob
; d5.w - spritesheet row of the bob
; a3.w - spritesheet width
; a4.w - spritesheet height
;*****************************************************************************************************************************************
draw_bob:
             movem.l    d0-a6,-(sp)

    ; calculates destination address (D channel)
             mulu.w     #DISPLAY_ROW_SIZE,d1      ; offset_y = y * DISPLAY_ROW_SIZE
             add.l      d1,a2                     ; adds offset_y to destination address
             move.w     d0,d6                     ; copies x
             lsr.w      #3,d0                     ; offset_x = x/8
             and.w      #$fffe,d0                 ; makes offset_x even
             add.w      d0,a2                     ; adds offset_x to destination address
    
    ; calculates source address (channels A,B)
             move.w     d2,d1                     ; makes a copy of bob width in d1
             lsr.w      #3,d1                     ; bob width in bytes (bob_width/8)
             mulu       d1,d4                     ; offset_x = column * (bob_width/8)
             add.w      d4,a0                     ; adds offset_x to the base address of bob's image
             add.w      d4,a1                     ; and bob's mask
             mulu       d3,d5                     ; bob_height * row
             move.w     a3,d1                     ; copies spritesheet width in d1
             asr.w      #3,d1                     ; spritesheet_row_size = spritesheet_width / 8
             mulu       d1,d5                     ; offset_y = row * bob_height * spritesheet_row_size
             add.w      d5,a0                     ; adds offset_y to the base address of bob's image
             add.w      d5,a1                     ; and bob's mask

    ; calculates the modulus of channels A,B
             move.w     a3,d1                     ; copies spritesheet_width in d1
             sub.w      d2,d1                     ; spritesheet_width - bob_width
             sub.w      #16,d1                    ; spritesheet_width - bob_width -16
             asr.w      #3,d1                     ; (spritesheet_width - bob_width -16)/8

    ; calculates the modulus of channels C,D
             lsr        #3,d2                     ; bob_width/8
             add.w      #2,d2                     ; adds 2 to the sprite width in bytes, due to the shift
             move.w     #DISPLAY_ROW_SIZE,d4      ; screen width in bytes
             sub.w      d2,d4                     ; modulus (d4) = screen_width - bob_width
    
    ; calculates the shift value for channels A,B (d6) and value of BLTCON0 (d5)
             and.w      #$000f,d6                 ; selects the first 4 bits of x
             lsl.w      #8,d6                     ; moves the shift value to the upper nibble
             lsl.w      #4,d6                     ; so as to have the value to insert in BLTCON1
             move.w     d6,d5                     ; copy to calculate the value to insert in BLTCON0
             or.w       #$0fca,d5                 ; value to insert in BLTCON0
                                                  ; logic function LF = $ca

    ; calculates the blit size (d3)
             lsl.w      #6,d3                     ; bob_height<<6
             lsr.w      #1,d2                     ; bob_width/2 (in word)
             or         d2,d3                     ; combines the dimensions into the value to be inserted into BLTSIZE

    ; calculates the size of a BOB spritesheet bitplane
             move.w     a3,d2                     ; copies spritesheet_width in d2
             lsr.w      #3,d2                     ; spritesheet_width/8
             and.w      #$fffe,d2                 ; makes even
             move.w     a4,d0                     ; spritesheet_height
             mulu       d0,d2                     ; multiplies by the height

    ; initializes the registers that remain constant
             bsr        wait_blitter
             move.w     #$ffff,BLTAFWM(a5)        ; first word of channel A: no mask
             move.w     #$0000,BLTALWM(a5)        ; last word of channel A: reset all bits
             move.w     d6,BLTCON1(a5)            ; shift value for channel A
             move.w     d5,BLTCON0(a5)            ; activates all 4 channels,logic_function=$CA,shift
             move.w     d1,BLTAMOD(a5)            ; modules for channels A,B
             move.w     d1,BLTBMOD(a5)
             move.w     d4,BLTCMOD(a5)            ; modules for channels C,D
             move.w     d4,BLTDMOD(a5)
             moveq      #N_PLANES-1,d7            ; number of cycle repetitions

    ; copy cycle for each bitplane
.plane_loop  bsr        wait_blitter
             move.l     a1,BLTAPT(a5)             ; channel A: Bob's mask
             move.l     a0,BLTBPT(a5)             ; channel B: Bob's image
             move.l     a2,BLTCPT(a5)             ; channel C: draw buffer
             move.l     a2,BLTDPT(a5)             ; channel D: draw buffer
             move.w     d3,BLTSIZE(a5)            ; blit size and starts blit operation

             add.l      d2,a0                     ; points to the next bitplane
             add.l      #DISPLAY_PLANE_SIZE,a2                                         
             dbra       d7,.plane_loop            ; repeats the cycle for each bitplane

             movem.l    (sp)+,d0-a6
             rts
```

We will call this routine in the main loop, as shown in the following code snippet:

```m68k
mainloop  bsr       wait_vblank
          bsr       swap_buffers

          bsr       scroll_background

          lea       ship_gfx,a0          ; ship's image address
          lea       ship_mask,a1         ; ship's mask address
          move.l    draw_buffer,a2       ; destination video buffer address
          move.w    #16,d0               ; x-coordinate of ship in px
          move.w    #81,d1               ; y-coordinate of ship in px
          move.w    #32,d2               ; ship width in px
          move.w    #30,d3               ; ship height in px
          move.w    #1,d4                ; spritesheet column of ship
          move.w    #0,d5                ; spritesheet row of ship
          move.w    #96,a3               ; spritesheet width
          move.w    #30,a4               ; spritesheet height
          bsr       draw_bob             ; draws player ship

          btst      #6,$bfe001           ; left mouse button pressed?
          bne       mainloop 
```

The complete code can be found [here](https://github.com/stefanocoppi/amiga_game_prog/blob/master/src/part13/part13.s).

By running the code we will get the output in the following image and video.

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/part13_output2.gif)

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/part13_output.png)




