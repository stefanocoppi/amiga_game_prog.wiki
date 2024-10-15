L'immagine sottostante rappresenta la mappa del primo livello di R-Type.

![](https://user-images.githubusercontent.com/4105671/154448630-652a392b-a325-4c42-9251-64dbc5a2f8e6.png)

L'intero livello ha dimensioni pari 4288x192 pixel a 16 colori. Se lo carichiamo interamente in memoria, occupa 411.648 bytes ovvero quasi l'intera memoria di un Amiga 500.

Come possiamo ridurre l'occupazione di memoria per questo livello?

L'idea è quella di suddividere l'intero livello in blocchi di 16 x 16 pixel, chiamati tile. Ad ogni blocco assegno un indice univoco. In questo modo posso creare una mappa costituita soltanto dagli indici dei blocchi. Tale mappa sarà rappresentata da una matrice di dimensioni 268 x 12. Supponendo di usare 1 byte per rappresentare gli indici dei tile, la mappa occuperà 3216 byte. Oltre alla tilemap, dobbiamo anche memorizzare tutti i tile. Un tile 16x16 a 4 bitplane occupa 128 byte. Supponendo di usare 256 tile, serviranno 256*128 = 32768 bytes. L'occupazione totale di memoria sarà pari a 32768 bytes per il tileset più 3216 bytes per la mappa, per un totale di 35984 bytes, contro i 411648 bytes necessari per memorizzare l'intera bitmap del livello. Questo approccio funziona poichè si riusano più volte gli stessi blocchi per creare la mappa del livello. Se, per assurdo, avessimo tutti blocchi che non si ripetono, il tileset occuperebbe quanto l'immagine iniziale del livello.

## Creazione della tilemap
Come posso creare una tilemap? Possiamo usare Pro Motion NG. Vediamo come fare, passo dopo passo.

Come prima cosa carichiamo l'immagine dell'intero livello di RType.

Dal menu 


Caricamento tileset.

Disegno di un tile.

Disegno di una colonna di tile.

Inizializzazione schermo.
