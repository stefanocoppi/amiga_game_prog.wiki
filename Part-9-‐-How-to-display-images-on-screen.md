So far the outputs of our tutorials have not been very exciting, but now we will start to show something more tangible. In fact, in this episode, we will learn how to make our Amiga display a color image.

Let's start by preparing the image: the starting point is a screen of the game that we are going to create, R-Type, in 16 colors in PNG format.
The first thing to do is to convert it to RAW format using the amigeconv tool, which we saw in the [previous episode](https://github.com/stefanocoppi/amiga_game_prog/wiki/Part-8-%E2%80%90-Graphics-file-formats).
So we have to type:

```
amigeconv -f bitplane -d 4 image.png image.raw
```

We also need to extract the palette data, using the following command:

```
amigeconv -f palette -p pal4 -c 16 image.png image.pal
```

To load the image and palette into memory we use the VASM Assembler `incbin` directive. However, we must remember that the graphic data must be loaded into a CHIP RAM memory segment, declared using the `section` directive.


```m68k
           section graphics,DATA_C

image      incbin "image.raw"
palette    incbin "image.pal"
```

## Palette
Now we need to understand how Amiga handles colors and then load the palette into memory.
Amigas with OCS/ECS chipsets have a palette of up to 32 colors. To set the colors of the palette, the registers called COLOR0 - COLOR31 are used, which correspond to the addresses $dff180 - $dff1be. The value to be written in the register has the following format:

| Bit 15-12 | Bit 11-8 | Bit 7-4 | Bit 3-0 |
|-----------|----------|---------|---------|
| Not used  | Red      | Green   | Blue    |

In total we will have 12 bits to define the color, so Amiga can display 2^12 = 4096 different colors.
As we saw in the lesson on Copper, to set the value of the custom chip registers we use the Copper MOVE instruction, creating a copperlist.
So let's start creating one, always in the CHIP memory segment created previously:

```m68k
               section graphics,DATA_C
               ...........

copperlist:
cop_palette:
               dc.w $0180,0 ; COLOR0
               dc.w $0182,0 ; COLOR1
               dc.w $0184,0 ; COLOR2
               dc.w $0186,0 ; COLOR3
               dc.w $0188,0 ; COLOR4
               dc.w $018a,0 ; COLOR5
               dc.w $018c,0 ; COLOR6
               dc.w $018e,0 ; COLOR7
               dc.w $0190,0 ; COLOR8
               dc.w $0192,0 ; COLOR9
               dc.w $0194,0 ; COLOR10
               dc.w $0196,0 ; COLOR11
               dc.w $0198,0 ; COLOR12
               dc.w $019a,0 ; COLOR13
               dc.w $019c,0 ; COLOR14
               dc.w $019e,0 ; COLOR15

               dc.w $ffff,$fffe  ; END of copperlist
```

Now we need to create a routine that loads the palette data from memory into the copperlist.

```m68k
NUM_COLORS EQU 16


load_palette:
         lea        palette,a0                                 ; pointer to palette data in memory
         lea        cop_palette+2,a1                           ; pointer to palette data in copperlist
         moveq      #NUM_COLORS-1,d7                           ; number of loop iterations
.loop:   move.w     (a0)+,(a1)                                 ; copy color value from memory to copperlist
         add.w      #4,a1                                      ; point to the next value in the copperlist
         dbra       d7,.loop                                   ; repeats the loop (NUM_COLORS-1) times

         rts
```


## Bitplanes
Now let's see how Amiga displays images.

The Amiga video processor reads the image information from memory and drives the electronic beam (raster) to draw the image on the monitor screen. An image on the screen is formed by moving the electronic beam from left to right, one line at a time from top to bottom. This process is repeated 50 times per second in the European PAL system or 60 times on NTSC systems.

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/raster.png)

But how are images encoded in memory? The concept of **Bitplane** is used. A bitplane is nothing more than a matrix of bits, having the same dimensions as the screen resolution. For example, if we have a low-resolution screen of 320x256 pixels, it will be represented by a bitplane made up of 256 lines of 320 bits each, or 40 bytes. With a single bitplane we can display images with only two colors, in fact the zero bits will represent pixels colored with the first color of the palette (COLOR0 register), while the 1 bits will represent pixels colored with the second color of the palette (COLOR1).

At this point the question might be: how do we represent images with more than 2 colors? The answer is: using more bitplanes. In fact if we have 2 bitplanes, we have 2^2=4 combinations, corresponding to the first 4 colors of the palette.
To know the color of a pixel, we must:
1. calculate the index N of the color in the palette
2. Read the element N of the palette

To calculate the index N of a pixel, simply read the value of the pixel in the various bitplanes and write them down, starting from the bitplane with the highest index, which will correspond to the most significant digit of the index.

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/bitplanes1.png)
![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/bitplanes2.png)

So with 3 bitplanes, we can display 2^3=8 different colors, while with 4 bitplanes the colors will be 2^4=16 and so with 5 bitplanes we will have 2^5=32 different colors. The OCS/ECS chipsets support a maximum of 5 bitplanes. The AGA chipset supports up to 8 bitplanes.
The bitplanes are normally stored one after the other.
So in the case of our 320x256 pixel resolution image with 16 colors, a bitplane is made up of 256 rows of 320 bits (40 bytes) each, with a total size of 10240 bytes. Having 16 colors, we will have to use 4 bitplanes. So we will first have 10240 bytes representing bitplane0, then 10240 bytes of bitplane1, 10240 bytes of bitplane2 and 10240 bytes of bitplane3. In total the image takes up 10240*4 = 40960 bytes, which must be equal to the size of the file in the raw format that we included. In this case the image was prepared in bitplane format by the conversion tool.

There is another way to store bitplanes: the INTERLEAVED one, that is, the first line of bitplane0 is stored, the first line of bitplane1, ..., the first line of bitplane3, the second line of bitplane0, the second line of bitplane1, etc... This format is always managed by the amigeconv tool that we used, however we will not use it in these tutorials.

At this point we have understood how an image is organized in memory and how it is drawn on the screen. But we still do not know how to tell the video processor where to read the image from in memory. There are registers called BPLxPT that contain the memory address of the various bitplanes.

| Register | Address |           |
|----------|---------|-----------|
| BPL0PT   | $dff0e0 | bitplane0 |
| BPL1PT   | $dff0e4 | bitplane1 |
| BPL2PT   | $dff0e8 | bitplane2 |
| BPL3PT   | $dff0ec | bitplane3 |

How do you specify the number of bitplanes to use? There is the BPLCON0 ($dff100) register, whose bits 12-14 indicate the number of active bitplanes.
It is good practice to always set bit 9 of this register to 1.

## Display window size

The visible portion of the screen, called the display window, is smaller than the entire monitor screen.

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/video_window.png)

Therefore, there are registers to set the start and end of the video window, DIWSTRT and DIWSTOP respectively.

| register | address | value                                       |
|----------|---------|---------------------------------------------|
| DIWSTRT  | $dff08e | bit 8-15 vertical position                  |
|          |         | bit 0-7 horizontal position                 |
| DIWSTOP  | $dff090 | bit 8-15 vertical position (add $1 as MSB)  |
|          |         | bit 0-7 horizontal position (add $1 as MSB) |

Typically a 320x256 lowres display in PAL format has the following values:
```
DIWSTRT  $2c81 ($81,$2c) = (129,44)
DIWSTOP  $2cc1 ($1c1,$12c) = (449,300)
```
Note that the DIWSTOP values ​​must be preceded by a $1 as the most significant bit.

There are also two registers to set the start and end position of reading data from memory, called DDFSTRT and DDFSTOP.

| register | address | format                                  | default PAL lowres value |
|----------|---------|-----------------------------------------|---------------|
| DDFSTRT  | $dff092 | bit 0-1: always 0                       | $38           |
|          |         | bit 2-7: horizontal position in pixel   |               |
|          |         | bit 8-15: always 0                      |               |
| DDFSTOP  | $dff094 | bit 0-1: always 0                       | $D0           |       
|          |         | bit 2-7: horizontal position in pixel   |               |
|          |         | bit 8-15: always 0                      |               |

The value of DDFSTRT is calculated with the following formula:
```
DDFSTRT = DIWSTRT.x/2 - 8

In fact DIWSTRT.x = 129/2 - 8 = 64 - 8 = 56 ($38)
```

The value of DDFSTOP is calculated with the following formula:
```
DDFSTOP = DDFSTART + 8 * (display_window_in_word -1)

In fact we have DDFSTOP = $38 + 8*(20 -1) = $38 + $98 = $D0
```

## Let's complete the copperlist

Now we can complete the copperlist to make this example work. We need to add settings to set the number of bitplanes, the size of the display window and data fetch, and the pointers to the bitplanes. The copperlist becomes the following:

```m68k
         SECTION    graphics_data,DATA_C                       ; segment loaded in CHIP RAM

image    incbin     "image.raw"
palette  incbin     "image.pal"

copperlist:  
         dc.w       DIWSTRT,$2c81                              ; display window start at ($81,$2c)
         dc.w       DIWSTOP,$2cc1                              ; display window stop at ($1c1,$12c)
         dc.w       DDFSTRT,$38                                ; display data fetch start at $38
         dc.w       DDFSTOP,$d0                                ; display data fetch stop at $d0
         dc.w       BPLCON1,0                                          
         dc.w       BPLCON2,0                                             
         dc.w       BPL1MOD,0                                             
         dc.w       BPL2MOD,0                                             

         dc.w       BPLCON0,$4200                              ; 4 bitplane lowres video mode
 
cop_palette:
         dc.w       COLOR00,0,COLOR01,0,COLOR02,0,COLOR03,0
         dc.w       COLOR04,0,COLOR05,0,COLOR06,0,COLOR07,0
         dc.w       COLOR08,0,COLOR09,0,COLOR10,0,COLOR11,0
         dc.w       COLOR12,0,COLOR13,0,COLOR14,0,COLOR15,0
         
bplpointers:
         dc.w       BPL1PTH,$0000,BPL1PTL,$0000
         dc.w       BPL2PTH,$0000,BPL2PTL,$0000
         dc.w       BPL3PTH,$0000,BPL3PTL,$0000
         dc.w       BPL4PTH,$0000,BPL4PTL,$0000

         dc.w       $ffff,$fffe                                ; end of copperlist
```

To initialize the bitplane pointers, we will write a routine that we can reuse:

```m68k
init_bplpointers:
         move.l     #image,d0                                  ; address of image in d0
         lea        bplpointers,a1                             ; bitplane pointers in a1
         move.l     #(N_PLANES-1),d1                           ; number of loop iterations in d1
.loop:
         move.w     d0,6(a1)                                   ; copy low word of image address into BPLxPTL (low word of BPLxPT)
         swap       d0                                         ; swap high and low word of image address
         move.w     d0,2(a1)                                   ; copy high word of image address into BPLxPTH (high word of BPLxPT)
         swap       d0                                         ; resets d0 to the initial condition
         add.l      #PLF_PLANE_SIZE,d0                         ; point to the next bitplane
         add.l      #8,a1                                      ; point to next bplpointer
         dbra       d1,.loop                                   ; repeats the loop for all planes
         rts 
```

Now we can finally put it all together like in this [listing](https://github.com/stefanocoppi/amiga_game_prog/blob/master/src/part9/part9.s).
If you run the program in the listing, you will get the following output, until you press the left mouse button to exit.

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/part9_output.png)