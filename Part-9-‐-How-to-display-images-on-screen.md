So far the outputs of our tutorials have not been very exciting, but now we will start to show something more tangible. In fact, in this episode we will learn how to make our Amiga display a color image.

Let's start by preparing the image: the starting point is a screen of the game that we are going to create, R-Type, in 16 colors in PNG format.
The first thing to do is to convert it to RAW format using the amigeconv tool, which we saw in the previous episodes.
So we have to type:

```
amigeconv -f bitplane -d 4 image.png image.raw
```

We also need to extract the palette data, using the following command:

```
amigeconv -f palette -p pal4 -c 16 image.png image.pal
```

To load the image and palette into memory we use the VASM Assembler `incbin` directive. However we must remember that the graphic data must be loaded into a CHIP RAM memory segment, declared using the `section` directive.


```m68k
           section graphics,DATA_C

image      incbin "image.raw"
palette    incbin "image.pal"
```

## Palette
Now we need to understand how Amiga handles colors and then load the palette.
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
        lea palette,a0              ; pointer to palette data in memory
        lea cop_palette+2,a1        ; pointer to palette data in copperlist
        moveq #NUM_COLORS-1,d7      ; number of loop iterations
.loop:  move.w (a0)+,(a1)           ; copy color value from memory to copperlist
        add.w #4,a1                 ; point to the next value in the copperlist
        dbra .loop,d7               ; repeats the loop (NUM_COLORS-1) times
        rts
```


## Bitplanes
Now let's see how Amiga displays images.
Il processore video di Amiga legge le informazioni dell'immagine dalla memoria e pilota il pennello elettronico per disegnare l'immagine sullo schermo del monitor. Un'immagine sullo schermo viene formata muovendo il pennello elettronico da destra verso sinistra, una linea per volta dall'alto verso il basso. Questo processo viene ripetuto 50 volte al secondo nel sistema europeo PAL.
Ma come vengono codificate le immagini in memoria? Viene usato il concetto di **Bitplane**. Un bitplane non è altro che una matrice di bit, avente come dimensioni quelle della risoluzione dello schermo. Ad esempio se abbiamo uno schermo in bassa risoluzione a 320x256 pixel, sarà rappresentato da un bitplane formato da 256 righe di 320 bit ciascuna ovvero 40 bytes. Con un solo bitplane possiamo visualizzare immagini a due soli colori, infatti i bit a zero rappresenteranno pixel colorati con il primo colore della palette (registro COLOR0), mentre quelli ad 1 rappresenteranno pixel colorati con il secondo colore della palette (COLOR1).

## Video window size




