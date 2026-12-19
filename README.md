# LIFT LAB 5.8 — Hybrid Coach

## Cosa cambia nella 5.8

- Hybrid Coach analizza le ultime quattro esposizioni valide dello stesso esercizio.
- Per gli esercizi con carico esterno usa l'1RM indicativo Epley, oltre al carico e alle ripetizioni.
- Per gli esercizi a corpo libero confronta le ripetizioni migliori.
- Per gli esercizi assistiti o con elastici confronta soltanto sedute con la stessa configurazione, evitando di mescolare assistenze diverse.
- Classifica la tendenza come progressione, stabilità / possibile stagnazione oppure regressione. Il confronto usa la media delle prime due e delle ultime due esposizioni; una variazione di almeno ±2% distingue una tendenza.
- RPE e qualità tecnica condizionano i suggerimenti. Se mancano, il Coach evita di proporre un aumento.
- I suggerimenti sono indicazioni: non cambiano automaticamente carichi o schede.
- Le decisioni accettate o ignorate conservano anche la motivazione e i dati utilizzati.
- Corretti gli asset PNG richiesti da manifest e service worker; cache offline aggiornata a 5.8.

## Dati e compatibilità

La chiave locale `ghisa`, la struttura `S/L` e il formato dei backup restano invariati. I dati personali non sono inclusi in questo pacchetto. Non è introdotta alcuna sincronizzazione cloud.

Prima di aggiornare, esporta un backup dall'app. Pubblica i file di questo pacchetto nella radice dello stesso repository e apri lo stesso URL su iPhone. Non cancellare i dati del sito e non cambiare URL/origine: i dati locali sono associati all'origine web.

## File da pubblicare

1. `index.html`
2. `manifest.webmanifest`
3. `sw.js`
4. `icon-180.png`
5. `icon-192.png`
6. `icon-512.png`
7. `gear-plates.png`
8. `gear-strength.png`

Questo README è il nono file del pacchetto; può restare nel repository.

## Verifiche eseguite

- Controllo sintattico JavaScript con Node.js.
- Test logici su progressione, stabilità, regressione, corpo libero ed esercizi assistiti.
- Verifica che tutti i file richiesti dal service worker siano presenti nel pacchetto.

Non sono ancora certificati il comportamento reale su Safari/iPhone, l'installazione PWA su dispositivo, l'audio del timer in background o il ripristino su un dispositivo con dati reali. Dopo la pubblicazione, verifica la versione 5.8, lo storico e l'inventario prima di eliminare qualsiasi vecchia copia.

## Revisione 5.8 – pacchetto aggiornato
- FIX-016: ritaglio sagomato CSS per Hex Dumbbells e Kettlebell; ripristinate le immagini originali ad alta risoluzione e le icone della 5.7. Nessun cambio ai pesi, ai dischi o agli elastici.
- FIX-017: touch-action: manipulation sui controlli di serie e quantità e font minimo 16 px negli input della serie; non disabilita il pinch zoom globale.
- FIX-018: 22 px di margine sopra il tasto Mostra mese / Solo settimana.
- Coach: tutte le configurazioni di una seduta sono considerate separatamente; serie senza ripetizioni positive o assistite senza elastico escluse; zavorra e resistenza confrontate a parità di carico esterno. Il suggerimento in allenamento è limitato alla configurazione effettiva della scheda e non propone più un numero di kg non verificato. Il RPE più alto tra esercizio e seduta condiziona il consiglio.
- Timer: logica e interfaccia invariati rispetto alla 5.7 approvata. Nuova cache PWA 5.8-2.

### Collaudo della revisione
PASS: 13 verifiche di regressione in Node con DOM simulato (massimali, backup storico reale, inventario, navigazione, timer, RPE, serie, chiusura seduta); 6 verifiche mirate del Coach (progressione con RPE alto, stabilità, regressione, modalità miste, resistenza e assistenza).
Non collaudati: aspetto grafico e gesture reali in Safari iOS; Chromium non si è avviato nell'ambiente. Il ritaglio CSS e lo spazio calendario vanno verificati visivamente. La funzione audio in background non è stata modificata. Il Coach è indicativo, non distingue automaticamente serie di riscaldamento non marcate e non prescrive il carico.
