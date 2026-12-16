# LIFT LAB 3.5 — Competition Blue

Questa release riparte dal codice sorgente GHISA 2.4.1, preservando il motore dati e lo storico degli allenamenti.

## Modifiche effettive
- Branding LIFT LAB e tema Competition Blue / navy.
- Nuova dashboard introduttiva con riepilogo del programma del giorno, sessioni settimanali, totale allenamenti e ultima sessione.
- Rimozione dalla schermata Calendario del pannello «Recupero di oggi», del modulo di importazione biometrica e dei relativi suggerimenti.
- Rimozione della scheda Salute dalla navigazione e del pannello di importazione Salute.
- Schermata Massimali aggiornata con stima 1RM Epley indicativa e barre dello storico ricavate dalle serie completate.
- Timer tra le serie, schede, calendario, esercizi, attrezzi e backup conservati.
- Manifest PWA aggiornato per LIFT LAB.

## Dati
I vecchi valori biometrici eventualmente presenti nel backup locale NON vengono cancellati automaticamente: sono mantenuti nascosti per non alterare o danneggiare backup e storico. Le nuove schermate non li mostrano e non offrono più importazione Salute. La cancellazione definitiva dal database richiede una migrazione separata, dopo un backup e un consenso esplicito.

## Test
Controllo sintattico JavaScript con Node.js superato. Restano necessari test manuali su iPhone e Mac: importazione backup, calendario, apertura allenamento, completamento serie, timer e ripristino.

## Pubblicazione
Esporta prima un backup dall'app in uso. Pubblica il contenuto della cartella `Ghisa-2.4-bumper` su GitHub Pages. Non sovrascrivere l'installazione iPhone finché non hai verificato il backup e il caricamento dello storico.

## Palette 3.6
Blu Competition e navy restano i colori dominanti; il giallo acido (#D7F000) è usato solo per piccoli accenti, indicatori di stato e dettagli di evidenza.

## Versione 3.7
Rimossa l'icona decorativa dall'intestazione interna dell'app: resta il wordmark LIFT LAB. L'icona ufficiale della PWA/iPhone nei file icon-180/192/512 rimane invariata.

## Versione 3.8
I titoli di tutte le schermate (`h1`, `h2`, `h3`) visualizzano la prima lettera in maiuscolo, mantenendo il resto del testo in minuscolo secondo lo stile sentence case.

## Versione 3.9 — sistema grafico unificato
Tutte le schermate condividono ora la stessa direzione visiva ispirata al banner TRAIN HARD. / PROGRESS SMART.: fondi navy e blu profondi, pannelli blu, titoli ad alto contrasto con accento verticale giallo acido, sottolineature e stati selezionati giallo acido. La dashboard mantiene il grande hero a due righe; schede, massimali, attrezzi, esercizi e calendario usano lo stesso linguaggio visivo.

## Versione 4.0 — hero uniforme su tutte le schermate
Introdotta un'intestazione grafica a due righe per ogni sezione, modellata sulla reference fornita: prima riga bianca, seconda riga giallo acido, caratteri extra-bold, maiuscolo, sfondo blu navy sfumato, kicker LIFT LAB e bordo laterale acid yellow. Titoli: TRAIN HARD / PROGRESS SMART, LE TUE / SCHEDE, FORZA / PROGRESSIONE, LA MIA / HOME GYM, LIBRERIA / ESERCIZI. Le intestazioni H1 preesistenti vengono rimosse dalla vista per evitare duplicazioni.

## 4.1
Riepilogo sessione, avanzamento serie, volume completato, confronto ultima seduta, duplicazione e riordino schede. Controllo sintattico effettuato; test browser e iPhone ancora necessari.

## 4.2 — Progressi e sicurezza
Nuova scheda Progressi: volume settimanale (4/8/12 settimane), frequenza, serie spuntate, distribuzione e massimo carico giornaliero per esercizio. Copia automatica locale della versione precedente prima di ogni modifica, esportabile e ripristinabile da Attrezzi. Importazione con controllo struttura e conferma. Rimossi i gestori di importazione biometrica; i dati storici restano compatibili. La copia locale non è sincronizzazione iCloud e non protegge dalla cancellazione dei dati del browser. Test Node con backup reale e DOM simulato: rendering delle sei schede, salvataggio e ripristino. Test browser bloccato dall'ambiente; Safari non verificato.
