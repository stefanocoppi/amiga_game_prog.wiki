What is the Blitter? It is a coprocessor specialized in copying blocks of memory and drawing lines. It is located in the Agnus chip. Its name comes from the acronym of "BLock Image Transfer" or transfer of image blocks. In jargon, the operations of copying image blocks are called "blit" operations or "blittings". Much of the graphics capabilities of the Amiga are due to this coprocessor, which is able to operate in parallel with the CPU, accessing the CHIP memory via DMA. We need to learn how to use it if we want to do graphics with the Amiga.

## DMA Channels
The Blitter accesses the CHIP RAM memory via DMA, without the need for the CPU. In this way the CPU is free to do other things during image copying operations, which generally require long times. This parallelism between the CPU and the coprocessors is the secret of the Amiga's efficiency.
The characteristic of the DMA channels used by the Blitter is that they have a width of 16 bits, so they are able to transfer one WORD at a time. For this reason, the DMA channels can only access memory addresses that are multiples of 16 bits, i.e. even ones.
The Blitter can use 3 DMA channels for input, called "A,B,C". For output it has only one channel, called "D".

How do you enable DMA channels? There is a BLTCON0 (Blitter Control Register 0) register, which has the following format:

| Register | Address | Bit position | Usage |
|----------|---------|--------------|-------|
| BLTCON0  | $dff040 | 12-15        | Shift value for channel A |
|          |         | 11           | Enable channel A          |
|          |         | 10           | Enable channel B          |
|          |         |  9           | Enable channel C          |
|          |         |  8           | Enable channel D          |
|          |         | 0-7          | Minterms selection        |

How do you specify the memory location to read from (channels A,B,C) or write to (channel D)? You use the BPLxPT registers, which are pointers to each DMA channel of the Blitter.

| Register | Address | Usage |
|----------|---------|-------|
| BPLAPT   | $dff050 | Pointer for Blitter Channel A |
| BPLBPT   | $dff04c | Pointer for Blitter Channel B |
| BPLCPT   | $dff048 | Pointer for Blitter Channel C |
| BPLDPT   | $dff054 | Pointer for Blitter Channel D |


## Logic functions
We have seen that the Blitter can use up to three DMA channels as input that read from memory and a single D channel as output. But what operations can it perform on the read data?

These operations are called logic functions or minterms and are specified by bits 0-7 of the BLTCON0 register.
The table below shows the values ​​for the most used logic functions.

| value of bit 0-7 of BLTCON0 | Logic function |
|-----------------------------|----------------|
| $F0                         | D = A          |
| $CA                         | D = AB + (NOT A)C |
| $0F                         | D = NOT A      |

The logic function in the second line is used to draw sprites, as we will see later.
For now, we will use the first logic function.

## Blitter busy
Before modifying any Blitter registers, you need to check that the Blitter is not already operating.
Bit 14 of the DMACONR register ($dff002) is called BBUSY and is set to 1 if the Blitter is performing an operation.
We can write a simple routine that waits until the Blitter is free, that is, until the BBUSY bit is zero.

```m68k
;*******************************************************************************************
; Wait for the blitter to finish
;*******************************************************************************************
wait_blitter:
.loop:
         btst.b     #6,DMACONR(a5)                                ; if bit 6 is 1, the blitter is busy
         bne        .loop                                         ; and then wait until it's zero
         rts 
```

## BLTSIZE and how to start Blitter
How do you tell the Blitter how much data to process? There is a register called BLTSIZE ($dff058). The Blitter specifies the size of the area to process as a rectangle. The height is measured in number of rows, while the width is measured in number of WORDS.
Bits 0-5 of BLTSIZE indicate the width, while bits 6-15 indicate the height.
How do you start the Blitter? The Blitter starts as soon as the BLTSIZE register is written. For this reason it must be the last register to be set.

## Modulus
![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/blitter_modulus.drawio.png)

Suppose we want to copy a 32 pixel wide image onto a 320 pixel wide screen. When the Blitter has copied the first line of the image onto the screen, it must move on to transferring the second line. We must tell the Blitter how many bytes it must skip before writing the second line of the image. This quantity is called **Modulus** and is calculated with the following formula:

```
Modulus = (H-L)/8

where H = destination image width in pixel
      L = source image width in pixel
```

If H=320 and L=32, the modulus of the D channel will be (320-32)/8 = 36.
If the source image is exactly 32 pixels wide, then its modulus will be zero.
To set the moduli for each Blitter channel, the following registers are used:

| Register   | Address  | Channel  |
|------------|----------|----------|
| BLTAMOD    | $dff064  | A        |
| BLTBMOD    | $dff062  | B        |
| BLTCMOD    | $dff060  | C        |
| BLTDMOD    | $dff066  | D        |


## Shift
We have seen that DMA channels operate on WORD and that their pointer addresses must be aligned to WORD, i.e. integer multiples of 16.
How do we draw an object via the Blitter with an x ​​coordinate that is not a multiple of 16? We must use the ability to shift the source data of channels A, B up to a maximum of 16 pixels.

| Register | Address  | Shift value  | Channel |
|----------|----------|--------------|---------|
|BLTCON0   | $dff040  | bit 12-15    | A       |
|BLTCON1   | $dff042  | bit 12-15    | B       |

We will see in detail how to use the shift in a future episode on drawing Bobs.

## Masking
The blitter has the ability to mask the first and last word of each line that passes through
the A channel. Masking means that the Blitter performs a logical AND operation between the read word and a mask.
The mask is specified in two registers called BLTAFWM ($dff044) and BLTALWM ($dff046), and they serve
respectively to indicate the mask of the first and last word of each line read through the A channel.
This functionality will be used for drawing the Bobs.

## Example of copying an image to the screen.
For the example of this episode, we will start from the listing in part 9.
Instead of pointing the bitplane pointers to a raw image, we point them to a completely cleared memory area.
This will make the displayed screen completely blank.
To create a cleared memory area in CHIP RAM, without taking up space in the file, there is the BSS_C segment.
So we will have to declare it as follows:

```m68k
;*******************************************************************************************
; BSS DATA
;*******************************************************************************************

         SECTION    bss_data,BSS_C

screen   ds.b       (PLF_PLANE_SIZE*N_PLANES)                  ; visible screen
```

To learn how to use the Blitter, we will copy a 32x32 pixel 16-color image from memory to the screen.
Let's start by including both the image and its palette in memory:

```m68k
         SECTION    graphics_data,DATA_C                       ; segment loaded in CHIP RAM

tile     incbin     "tile.raw"
palette  incbin     "rtype.pal"
```

Let's create a routine that copies this image to the visible screen:

```m68k
;*******************************************************************************************
; Draw a 32x32 pixel tile using blitter
;
; parameters:
; a1 - address where draw the tile
;*******************************************************************************************
draw_tile:
         movem.l    d0-d1/a0-a1,-(sp)                             ; copy registers into the stack

         moveq      #N_PLANES-1,d1
         lea        tile,a0                                       ; source image address
         bsr        wait_blitter
         move.w     #$ffff,BLTAFWM(a5)                            ; don't use mask
         move.w     #$ffff,BLTALWM(a5)
         move.w     #$09f0,BLTCON0(a5)                            ; enable channels A,D
                                                                  ; logical function = $f0, D = A
         move.w     #0,BLTCON1(a5)
         move.w     #0,BLTAMOD(a5)
         move.w     #(DISPLAY_WIDTH-IMAGE_WIDTH)/8,BLTDMOD(a5)    ; D channel modulus
.loop:
         bsr        wait_blitter
         move.l     a0,BLTAPT(a5)                                 ; source address
         move.l     a1,BLTDPT(a5)                                 ; destination address
         move.w     #64*32+2,BLTSIZE(a5)                          ; blit size: 32 rows for 2 words
         add.l      #IMAGE_PLANE_SIZE,a0                          ; advances to the next plane
         add.l      #DISPLAY_PLANE_SIZE,a1
         dbra       d1,.loop
         bsr        wait_blitter

         movem.l    (sp)+,d0-d1/a0-a1                             ; restore registers values from the stack
         rts
```

Notice that 4 blit operations are performed, one for each bitplane, using a loop.
After each blit operation, the source and destination addresses are incremented to point to the next plane.

The `draw_tile` routine must be called after the call to `init_bplpointers`.
We need to initialize the a1 register with the address where we want to draw the tile.
Suppose we want to display it at the center of the screen. The x and y coordinates must be loaded into the d0,d1 registers.
We need to calculate the y_offset and x_offset to add to the base address of the screen.
The vertical offset is simply the y position multiplied by the size in bytes of a display row, DISPLAY_ROW_SIZE.
The horizontal offset is the x position divided by 8. Note that instead of division, we use a right shift, since the division instruction takes more clock cycles than the shift.

```m68k
main:
         bsr        init
         bsr        load_palette
         bsr        init_bplpointers
         move.w     #(320-32)/2,d0                                ; x position
         move.w     #(256-32)/2,d1                                ; y position
         mulu       #DISPLAY_ROW_SIZE,d1                          ; y_offset = y * DISPLAY_ROW_SIZE
         asr.w      #3,d0                                         ; x_offset = x/8
         add.w      d1,d0                                         ; sum the offsets
         ext.l      d0
         lea        screen,a1
         add.l      d0,a1                                         ; sum the offset to a1
         bsr        draw_tile

mainloop:
         ...
```

In the `init `routine we added a call to the `_LVOOwnBlitter `routine of `graphics.library`, which grants exclusive use of the Blitter to the application.
In the `shutdown `routine we added a call to the `_LVODisownBlitter` routine of `graphics.library`, to release the use of Blitter to other processes.

The complete listing can be downloaded [here](https://github.com/stefanocoppi/amiga_game_prog/blob/master/src/part10/part10.s).

By compiling the program and running it, you will get the image below, which shows a tile with which we will build the level of our R-Type clone.

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/part10_output.png)