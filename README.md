# LIFT LAB 5.0 — Hybrid Performance System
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
