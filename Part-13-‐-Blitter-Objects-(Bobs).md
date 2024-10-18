## Need to use Blitter Objects (Bobs)

2D video games make extensive use of animated characters, called in jargon [**"Sprite"**](https://en.wikipedia.org/wiki/Sprite_(computer_graphics)).
The Amiga hardware provides the ability to manage up to 8 sprites per scan line.
However, these sprites can only have 4 colors and be a maximum of 16 pixels wide. If you want to use 16 colors, you must use two "attached" sprites and therefore the number of sprites per line drops to 4.
Given all these limitations, it is not possible to use only hardware sprites to make a video game.
Then there is the possibility of drawing sprites using the Blitter. In jargon these sprites are called **"Bobs"** or Blitter OBjects.
Below we will see how to draw a Bob with the Blitter.

## Mask concept

A basic requirement of a sprite is that it must have a transparent background.
How do we indicate the solid and transparent parts of a sprite image?

We use the concept of **mask**. This is a 1-bitplane image, where the transparent parts are set to zero, while the solid parts are set to one. The image below shows a sprite and its mask.

It is possible to automatically generate the mask from the color image of the sprite. Using the `amigeconv` tool we need to type the following command:

```
amigeconv -f bitplane -m image.png image.mask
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

## Shifting and Masking the last word

In part 12 we saw that to copy an image with the Blitter in an x ​​position that is not a multiple of 16 we need to use the shift register. This explains why we used the A, B channels for the mask and the image, since only these two channels have the shifter.

When we perform a shift to the right, the bits that enter from the left are set to zero for the first word, while those that exit from the previous word are used for the others. The bits that exit to the left of the last word would instead end up in the first word of the next line. But this behavior is not wanted, because it alters the image.

To avoid altering the sprite image during the shift, we must add 16 zeroed pixels after each line of the image. This empty space will accommodate the bits that exit from the shift of the last word and therefore the image will remain intact. Some graphics export tools are able to add this strip of 16 zeroed pixels to the image. However, adding the empty strip increases the size of the sprite images.

Is there a way to avoid the increase in size?

Let's remember that the Blitter allows us to mask the first and last word of the A channel. In this case we must set the mask of the last word to $0000, so that the background is always taken for the entire 16 pixel word. Obviously we must increase the horizontal size of the Blitter window by 1 word compared to the width of the image.


## Bob Drawing

Now we can try to draw a Bob over the scrolling background seen in part 12. We will reuse the code of part 12.

As an image we use the R-Type player's spaceship, shown in the following figure.

First we export the raw file and the mask using the amigeconv tool:

Now we load the two images into the ram chip segment:

To draw the Bob we create a new routine, called `draw_bob`. We try to make it as generic as possible, because we will use it very often. The input parameters are the following:
* a
* b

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
; d2.w - width in px
; d3.w - height in px
;*****************************************************************************************************************************************
draw_bob:
              movem.l    d0-a6,-(sp)

    ; calculates destination address (D channel)
              mulu.w     #DISPLAY_ROW_SIZE,d1                                     ; offset_y = y * DISPLAY_ROW_SIZE
              add.l      d1,a2                                                    ; adds offset_y to destination address
              move.w     d0,d6                                                    ; copies x
              lsr.w      #3,d0                                                    ; offset_x = x/8
              and.w      #$fffe,d0                                                ; makes offset_x even
              add.w      d0,a2                                                    ; adds offset_x to destination address
              
    ; calculates the shift value for channels A,B
              and.w      #$000f,d6                                                ; selects the first 4 bits of x
              lsl.w      #8,d6                                                    ; moves the shift value to the upper nibble
              lsl.w      #4,d6                                                    ; so as to have the value to insert in BLTCON1
              move.w     d6,d5                                                    ; copy to calculate the value to insert in BLTCON0
              or.w       #$0fca,d5                                                ; value to insert in BLTCON0
                                                                                  ; logic function LF = $ca

    ; calculates the size of a BOB bitplane
              lsr.w      #3,d2                                                    ; width/8
              and.w      #$fffe,d2                                                ; makes even
              move.w     d2,d0                                                    ; copy
              mulu       d3,d2                                                    ; multiplies by the height

    ; calculates the modulus of channels C,D
              add.w      #2,d0                                                    ; adds 2 to the width in bytes, due to the shift
              move.w     #DISPLAY_ROW_SIZE,d4                                     ; screen width in bytes
              sub.w      d0,d4                                                    ; modulus (d4) = screen_width - bob_width
    
    ; calculates the blit size
              lsl.w      #6,d3                                                    ; height<<6
              lsr.w      #1,d0                                                    ; width/2 (in word)
              or         d0,d3                                                    ; combines the dimensions into the value to be inserted into BLTSIZE

    ; initializes the registers that remain constant
              bsr        wait_blitter
              move.w     #$ffff,BLTAFWM(a5)                                       ; first word of channel A: no mask
              move.w     #$0000,BLTALWM(a5)                                       ; last word of channel A: reset all bits
              move.w     d6,BLTCON1(a5)                                           ; shift value for channel A
              move.w     d5,BLTCON0(a5)                                           ; activates all 4 channels,logic_function=$CA,shift
              move.w     #$fffe,BLTAMOD(a5)                                       ; modulus -2 to go back 2 bytes due to the extra word introduced for the shift
              move.w     #$fffe,BLTBMOD(a5)
              move.w     d4,BLTCMOD(a5)                                           ; modules for channels C,D
              move.w     d4,BLTDMOD(a5)
              moveq      #N_PLANES-1,d7                                           ; number of cycle repetitions

    ; copy cycle for each bitplane
.plane_loop:
              bsr        wait_blitter
              move.l     a1,BLTAPT(a5)                                            ; channel A: Bob's mask
              move.l     a0,BLTBPT(a5)                                            ; channel B: Bob's image
              move.l     a2,BLTCPT(a5)                                            ; channel C: draw buffer
              move.l     a2,BLTDPT(a5)                                            ; channel D: draw buffer
              move.w     d3,BLTSIZE(a5)                                           ; blit size and starts blit operation

              add.l      d2,a0                                                    ; points to the next bitplane
              add.l      #DISPLAY_PLANE_SIZE,a2                                         
              dbra       d7,.plane_loop                                           ; repeats the cycle for each bitplane

              movem.l    (sp)+,d0-a6
              rts
```

The complete code can be found here.

By running the code we will get the output in the following image and video linked below.



