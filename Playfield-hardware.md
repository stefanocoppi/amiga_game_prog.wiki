Finora gli output dei nostri tutorial non erano molto emozionanti, ma adesso inizieremo a mostrare qualcosa di più tangibile. Infatti in questa puntata impareremo a far visualizzare un'immagine a colori al nostro Amiga.

Cominciamo con preparare l'immagine: la base di partenza è una schermata del gioco che andremo a creare, R-Type, in 16 colori in formato PNG.
La prima cosa da fare è convertirla in formato RAW usando il tool amigeconv, che abbiamo visto nelle puntate precedenti.
Quindi dobbiamo digitare:

```
amigeconv -f bitplane -d 4 image.png image.raw
```

Dobbiamo anche estrarre i dati della palette, usando il seguente comando:

```
amigeconv -f palette -p pal4 -c 16 image.png image.pal
```

Per caricare in memoria l'immagine e la palette usiamo la direttiva `incbin `dell'Assembler VASM. Tuttavia dobbiamo ricordarci che i dati grafici vanno caricati in un segmento di memoria CHIP RAM, dichiarato usando la direttiva `section`.


```m68k
           section graphics,DATA_C

image      incbin "image.raw"
palette    incbin "image.pal"
```

Adesso dobbiamo capire come Amiga gestisce i colori e poi caricare la palette.

## Palette

Adesso vediamo come fa Amiga a visualizzare le immagini.

## Bitplanes

## Dimensioni della finestra video




