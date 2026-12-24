# Le mie carte fedeltà

Versione personale e minima di un portafoglio di carte fedeltà: aggiungi una carta (nome del negozio + numero), tocca la carta per mostrare il codice a barre a schermo intero.

Non contiene codice, dati o loghi di altre app. È un file HTML singolo.

## Uso

- Apri `index.html` nel browser del telefono, oppure usa la versione pubblicata su GitHub Pages (quando attiva).
- Sul telefono: menu del browser → "Aggiungi a schermata Home".
- Le carte restano salvate solo nel browser di quel dispositivo (localStorage). Cambiando browser o cancellando i dati del sito le carte si perdono.

## Limiti noti

- Codice a barre in formato CODE128. Alcuni codici (es. EAN-13 dei supermercati) richiedono un formato diverso: da aggiungere se serve.
- Nessun backup né sincronizzazione tra dispositivi.
- Il codice a barre usa la libreria JsBarcode da CDN: serve connessione alla prima apertura.
