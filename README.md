# LIFT LAB 5.7 — Hybrid Performance System
Pubblicare i file di questa cartella nella radice del repository esistente. Prima esportare il backup dall'app. Non pubblicare i JSON personali. La chiave locale ghisa e il formato S/L restano invariati; import compatibile con i backup Ghisa. Nessuna sincronizzazione cloud.

Novità: grafici temporali per alzata (massimo, volume, ripetizioni, 1RM indicativo), filtri 4/8/12 settimane o tutto, storico; modalità focus; diario tecnico e RPE per seduta/esercizio; suggerimento contestuale condizionato al feedback precedente, annotabile o ignorabile; calcolatore dischi; percentuale massimale nelle schede; spostamento sedute non iniziate verso date libere; indicatore sedute passate non chiuse; correzione titolo programma e riferimento icona Apple. La chiusura seduta non modifica più automaticamente i carichi della scheda. Timer con vibrazione se supportata e rilascio wake lock. Backup locale precedente già presente.

Verifiche: sintassi JS e service worker; rendering simulato delle sei sezioni con copia del database originale; grafico Snatch, cambio metrica e periodo, salvataggio feedback, snapshot, focus e calcolatore. Chromium ha bloccato la navigazione locale per policy; non sono stati verificati layout reale, interazioni complete, Safari, installazione PWA, suono/vibrazione o aggiornamento icona su iPhone. Non è una release certificata. Restano da approfondire analisi stagnazioni, storico decisioni completo, proposta strutturata prossima seduta, verifica ergonomia a una mano e test completi import/ripristino.

## 5.1 — revisione correttiva
- Timer con scadenza persistente e avviso differito; iOS non garantisce audio in background. Usare il timer nativo Orologio se serve un allarme a schermo bloccato.
- Record di carico anche su serie multiple; esclusione delle serie con elastici.
- Modifica, cambio gruppo, eliminazione o archiviazione degli esercizi personalizzati.
- Nomi inglesi visualizzati mantenendo gli identificatori storici.
- Inventario elastici e selezione multipla per serie, con resistenza nominale e modalità.
- Test Node con DOM simulato: sei schermate, record, eliminazione, scadenza timer. Safari/iPhone non collaudati.
- Restano da completare: grafici specifici assistenza, gestione completa inventario, coach avanzato e collaudo browser.

## 5.2 — revisione
Ricerca bilingue, peso medio, storico elastici e decisioni Coach, modifica inventario. Timer invariato.

5.3: selezione grafica elastici, modalità adattive per serie. Immagini incorporate offline.


## 5.4 – Power Bands inventory
Quantità per colore con immagini integrate; selezione ripetuta fino alla quantità disponibile.

## 5.5 Visual Home Gym
Inventario grafico dischi, manubri e kettlebell; quantità individuali. Alcuni pesi non hanno ancora render dedicati.


5.6: inventario standard separato, pesi concordati, immagini dischi corrette. Dati preesistenti conservati.


## 5.7 — Compact Training (18 dicembre 2026)

- **Massimali:** all'avvio, all'importazione e al ripristino viene recuperato il carico massimo reale dalle serie spuntate, anche multiple e nelle sedute aperte. Le equivalenze Squat / Back Squat, Panca piana / Bench Press e gli altri nomi inglesi noti mantengono gli identificatori originari delle schede e dello storico. Il riferimento non diminuisce automaticamente; il record registrato, il massimo di una singola e la stima Epley sono distinti. Serie assistite, con elastici o a corpo libero escluse dal record di carico.
- **RPE:** scala 1–10 colorata con descrizione e possibilità di cancellare la valutazione ("Non indicato") nella seduta o nel singolo esercizio.
- **Timer:** -30s / +30s / Salta, barra del tempo restante, pulsanti senza ritorno a capo e scadenza persistente. Nessuna modifica alla gestione dell'audio in background: BUG-001 rimane sospeso come concordato.
- **Elastici:** stessa grafica della 5.6; selezione più compatta con tre colonne anche su iPhone e conteggio selezionati/disponibili.
- **Home Gym:** griglia 5 colonne dischi, 4 manubri e 3 kettlebell su desktop; due colonne su schermi piccoli, ultimo elemento dispari centrato. Immagini originali approvate mostrate con ritagli e maschere CSS per contorni più puliti, senza ricampionare le immagini. Due asset PNG aggiunti e inclusi nella cache offline. I pesi standard concordati sono conservati. Corretto il parsing della vecchia lista pesi separata da virgole.
- **Dati:** chiave locale ghisa, struttura S/L, formato backup e icone originali mantenuti. Nessun dato personale incluso nel pacchetto.

**Installazione:** prima esportare un backup dall'iPhone. Estrarre lo ZIP e pubblicare tutti e nove i file nella radice del repository esistente (inclusi gear-plates.png e gear-strength.png). Non pubblicare backup personali. Aprire lo stesso URL su iPhone; verificare il numero di versione 5.7 e la presenza dello storico. Non cancellare i dati del sito. La grafica è incorporata o servita dagli asset locali e non richiede un servizio a pagamento.

**Collaudo:** test automatici Node con DOM simulato su copia del backup Ghisa (18 schede, 3 allenamenti, 2 chiusi), sei sezioni, recupero massimali/alias, aggiornamento serie, grafici, backup/importazione/ripristino, RPE, timer e selezione elastici. Controllo archivio e asset offline. Il browser locale non è disponibile; visualizzazione e maschere CSS, audio, PWA e Safari/iPhone reali non sono stati collaudati sul dispositivo.
