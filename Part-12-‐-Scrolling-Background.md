## Scorrimento basato sul Blitter
Il videogioco che stiamo creando, un clone del famoso shoot'em up R-Type, richiede lo scorrimento dello sfondo verso sinistra.

La tecnica di scrolling che vogliamo usare è basata sul Blitter. Facendo riferimento alla figura seguente, abbiamo un'immagine dell'intero livello di gioco, lunga diversi schermi. Il rettangolo evidenziato in blue rappresenta la telecamera, che ha la stessa grandezza dello schermo, ed inquadra una parte del livello. Spostando la telecamera verso destra, otteniamo lo scorrimento del livello. Per visualizzare su schermo la parte inquadrata dalla telecamera, dobbiamo fare un blit della porzione inquadrata del livello sullo schermo.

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
