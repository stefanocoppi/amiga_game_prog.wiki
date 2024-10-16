## Blitter-based scrolling
The video game we are creating, a clone of the famous shoot'em up R-Type, requires the background to scroll to the left.

The scrolling technique we want to use is based on Blitter. The reason is that the code is simpler when you combine scrolling with sprite drawing. In fact, since we completely redraw the background at each frame, we can simply draw the sprites over the background without worrying about restoring the background. Also, managing hardware scrolling together with double buffering is complicated. Often the dual playfield mode is used: you have two overlapping screens. On the lower one you draw the scrolling background, using hardware scrolling. On the upper screen you draw the sprites, with double buffering. Obviously the background of the upper screen is transparent. However, this technique would require 8 bitplanes in total, 4 for each screen. It could only be used with Amigas equipped with an AGA chipset.

Referring to the following figure, we have an image of the entire game level, several screens long. The rectangle highlighted in blue represents the camera, which has the same size as the screen, and frames a part of the level. By moving the camera to the right, we get the level to scroll. To display the part framed by the camera on the screen, we need to blit the framed portion of the level on the screen.

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/blitter_scrolling1.png)

Abbiamo visto nell'episodio 11 che non abbiamo abbastanza memoria per memorizzare l'intero livello come un'unica immagine. Per ovviare a questo problema abbiamo utilizzato una tilemap per rappresentare il livello.

Come facciamo allora a realizzare lo scrolling usando la tilemap?

Immaginiamo di avere un'area grande quanto due schermate, sulla quale può scorrere la telecamera. Fare riferimento allo scenario A della figura sottostante. Facciamo scorrere la telecamera di un pixel alla volta verso destra, come nello scenario B. Quando la telecamera raggiunge una posizione x multipla di 16, disegniamo due colonne di tile alle estremità sinistra e destra della telecamera, prelevando i tile dalla tilemap (scenario C).
Riprendiamo lo scorrimento e ripetiamo gli stessi passaggi (scenario D). Quando la telecamera raggiunge l'estremità dello sfondo (scenario E), notiamo che la parte sinistra e quella destra dello sfondo hanno lo stesso contenuto. Quindi possiamo riposizionare la telecamera alla posizione iniziale (scenario F) senza che l'immagine mostrata cambi. A questo punto possiamo riprendere il procedimento dall'inizio.
In questo modo riusciamo a scorrere una tilemap di lunghezza arbitraria, usando soltanto una superficie pari al doppio dello schermo.

Ovviamente per visualizzare la porzione di sfondo inquadrata dalla telecamera usiamo il Blitter.

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/blitter_scrolling2.png)

## Preparazione del codice

## Disegno dello sfondo mediante Blitter

## Vertical Blank

## Scorrimento dello sfondo

## Nascondere i primi 16 pixel per eliminare il disturbo

## Double buffering
