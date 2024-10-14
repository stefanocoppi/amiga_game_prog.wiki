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
waitblit:
    rts
```

## BLTSIZE and how to start Blitter
How do you tell the Blitter how much data to process? There is a register called BLTSIZE ($dff058). The Blitter specifies the size of the area to process as a rectangle. The height is measured in number of rows, while the width is measured in number of WORDS.
Bits 0-5 of BLTSIZE indicate the width, while bits 6-15 indicate the height.
How do you start the Blitter? The Blitter starts as soon as the BLTSIZE register is written. For this reason it must be the last register to be set.

## Modulus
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
Per l'esempio di questo episodio, partiremo dal listato della parte 9.
Anzichè far puntare i bitplane pointers ad un'immagine raw, li facciamo puntare ad un'area di memoria completamente azzerata.
Così facendo lo schermo visualizzato sarà completamente vuoto e nero.
Per creare un'area di memoria azzerata in CHIP RAM, senza occupare spazio nel file, esiste il segmento BSS_C.
Quindi dovremo dichiararla nel seguente modo:

```m68k
;*******************************************************************************************
; BSS DATA
;*******************************************************************************************

         SECTION    bss_data,BSS_C

screen   ds.b       (PLF_PLANE_SIZE*N_PLANES)                  ; visible screen
```

Per imparare ad usare il Blitter, copieremo un'immagine di dimensioni 32x32 pixel a 16 colori dalla memoria sullo schermo.
Iniziamo ad includere sia l'immagine che la sua palette in memoria:

```m68k
         SECTION    graphics_data,DATA_C                       ; segment loaded in CHIP RAM

tile     incbin     "tile.raw"
palette  incbin     "rtype.pal"
```

Creiamo una routine che copia questa immagine sullo schermo visibile:

```m68k
```