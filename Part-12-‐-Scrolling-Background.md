## Scorrimento basato sul Blitter
Il videogioco che stiamo creando, un clone del famoso shoot'em up R-Type, richiede lo scorrimento dello sfondo verso sinistra.

La tecnica di scrolling che vogliamo usare è basata sul Blitter. Facendo riferimento alla figura seguente, abbiamo un'immagine dell'intero livello di gioco, lunga diversi schermi. Il rettangolo evidenziato in blue rappresenta la telecamera, che ha la stessa grandezza dello schermo, ed inquadra una parte del livello. Spostando la telecamera verso destra, otteniamo lo scorrimento del livello. Per visualizzare su schermo la parte inquadrata dalla telecamera, dobbiamo fare un blit della porzione inquadrata del livello sullo schermo.

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/blitter_scrolling1.png)

* Scroll infinito
* Scroll basato su due schermi affiancati
* Copia colonne dalla mappa
* Nascondere i primi 16 pixel per eliminare il disturbo
* Double buffering
* Attendere una linea del raster
* Vertical Blank