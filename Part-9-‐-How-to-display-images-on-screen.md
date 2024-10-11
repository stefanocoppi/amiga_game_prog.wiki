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
Gli Amiga dotati dei chipset OCS/ECS hanno una palette di un massimo di 32 colori. Per impostare i colori della palette, si usano i registri denominati COLOR0 - COLOR31, che corrispondono agli indirizzi $dff180 - $dff1be. Il valore da scrivere nel registro ha il seguente formato:
| Bit 15-12 | Bit 11-8 | Bit 7-4 | Bit 3-0 |
|-----------|----------|---------|---------|
| Not used  | Red      | Green   | Blue    |

Quindi in tutto avremo 12 bit per definire il colore, quindi Amiga può visualizzare 2^12 = 4096 colori diversi.
Come abbiamo visto nella lezione sul Copper, per impostare il valore dei registri dei chip custom usiamo l'istruzione MOVE del Copper, creando una copperlist.
Iniziamo quindi a crearne una, sempre nel segmento di memoria CHIP creato in precedenza:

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

Adesso dobbiamo creare una routine che carica i dati della palette dalla memoria nella copperlist.

```m68k
NUM_COLORS EQU 16

load_palette:
        lea palette,a0              ; puntatore ai dati della palette in memoria
        lea cop_palette+2,a1        ; puntatore ai dati della palette nella copperlist
        moveq #NUM_COLORS-1,d7      ; numero di ripetizioni del loop
.loop:  move.w (a0)+,(a1)           ; copia il valore del colore da memoria alla copperlist
        add.w #4,a1                 ; punta al prossimo valore nella copperlist
        dbra .loop,d7               ; ripete il loop NUM_COLORS-1 volte
        rts
```


## Bitplanes
Now let's see how Amiga displays images.

## Video window size




