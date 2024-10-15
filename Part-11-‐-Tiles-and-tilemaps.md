L'immagine sottostante rappresenta la mappa del primo livello di R-Type.

![](https://user-images.githubusercontent.com/4105671/154448630-652a392b-a325-4c42-9251-64dbc5a2f8e6.png)

L'intero livello ha dimensioni pari 4288x192 pixel a 16 colori. Se lo carichiamo interamente in memoria, occupa 411.648 bytes ovvero quasi l'intera memoria di un Amiga 500.

Come possiamo ridurre l'occupazione di memoria per questo livello?

L'idea è quella di suddividere l'intero livello in blocchi di 16 x 16 pixel, chiamati tile. Ad ogni blocco assegno un indice univoco. In questo modo posso creare una mappa costituita soltanto dagli indici dei blocchi. Tale mappa sarà rappresentata da una matrice di dimensioni 268 x 12. Supponendo di usare 1 byte per rappresentare gli indici dei tile, la mappa occuperà 3216 byte. Oltre alla tilemap, dobbiamo anche memorizzare tutti i tile. Un tile 16x16 a 4 bitplane occupa 128 byte. Supponendo di usare 256 tile, serviranno 256*128 = 32768 bytes. L'occupazione totale di memoria sarà pari a 32768 bytes per il tileset più 3216 bytes per la mappa, per un totale di 35984 bytes, contro i 411648 bytes necessari per memorizzare l'intera bitmap del livello. Questo approccio funziona poichè si riusano più volte gli stessi blocchi per creare la mappa del livello. Se, per assurdo, avessimo tutti blocchi che non si ripetono, il tileset occuperebbe quanto l'immagine iniziale del livello.

## Creazione della tilemap
Come posso creare una tilemap? Possiamo usare Pro Motion NG. Vediamo come fare, passo dopo passo.

Come prima cosa carichiamo l'immagine dell'intero livello di RType.

Dal menu "Tile Mapping", selezionare la voce "Turn Project into Tile Maps...", come mostrato dalla figura sottostante.

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/tilemap_creation01.png)

Nella finestra che compare, "Tile Mapping Settings", si possono impostare le dimensioni di un tile. Lasciamo le dimensioni di default, 16 x 16 pixel. Invece impostiamo il colore del tile 0 con il colore 0 della palette.

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/tilemap_creation02.png)

Il risultato della creazione è raffigurato nell'immagine di seguito. Nella parte alta viene mostrato il tileset, ovvero l'insieme dei tile. Mentre nella parte centrale viene mostrata la tilemap.

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/tilemap_creation03.png)

Dal menu "Tile Mapping", selezioniamo la voce "Optimize" per ottimizzare la creazione della mappa, eliminando tile duplicati etc...

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/tilemap_creation04.png)

Dal menu "Tile Mapping", selezioniamo la voce "Export All" per esportare tileset e tilemap. Comparirà la finestra mostrata di sotto. In questa finestra possiamo impostare il numero di colonne del tileset. In questo caso lasciamo il valore di default, 20. Modifichiamo invece il "Tile Map File Type" impostandolo a "TXM- Text Tile Map", ovvero un formato testuale separato da virgole. Possiamo selezionare la directory in cui salvare i file ed il nome.
Premendo il pulsante "Export" otterremo i file, che saranno i seguenti:
* immagine PNG contenente il tileset
* file csv contenente la tilemap

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/tilemap_creation06.png)


Caricamento tileset.

Disegno di un tile.

Disegno di una colonna di tile.

Inizializzazione schermo.
