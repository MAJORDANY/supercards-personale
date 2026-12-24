# Le mie carte fedeltà

Versione personale e minima di un portafoglio di carte fedeltà: aggiungi una carta (nome del negozio + numero), tocca la carta per mostrare il codice a barre a schermo intero.

Non contiene codice, dati o loghi di altre app. È un file HTML singolo.

## Uso

- Apri `index.html` nel browser del telefono, oppure usa la versione pubblicata su GitHub Pages (quando attiva).
- Sul telefono: menu del browser → "Aggiungi a schermata Home".
- Le carte restano salvate solo nel browser di quel dispositivo (localStorage). Cambiando browser o cancellando i dati del sito le carte si perdono.

## Limiti noti

- Codici a barre: EAN-13 se il numero ha 13 cifre con checksum valido, altrimenti CODE128.
- Scansione con la fotocamera solo nei browser che supportano BarcodeDetector (Chrome su Android). Altrimenti inserisci il numero a mano.
- Nessun backup né sincronizzazione tra dispositivi.
- Il codice a barre usa la libreria JsBarcode da CDN: serve connessione alla prima apertura.
