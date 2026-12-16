# Ghisa 2.4 — Connected Edition

Costo Ghisa: 0 €. Nessun dato personale incluso. Prima di aggiornare esporta il backup dalla versione precedente; conserva entrambe le copie. Importa il backup nella nuova app solo se non contiene dati più recenti. L'importazione Salute non modifica schede o allenamenti.

## Installazione
Pubblica i soli file dell'app su GitHub Pages (repository pubblico gratuito, Settings > Pages > Deploy from branch main / root). Non pubblicare backup o file sanitari. Apri lo stesso URL HTTPS su Mac e iPhone. Safari: Aggiungi alla schermata Home su iPhone, Aggiungi al Dock su Mac. Apri online almeno una volta. Per prova locale apri index.html; il ritorno da Comandi Rapidi richiede HTTPS.

## Comando Rapido Ghisa Salute (da configurare su iPhone)
1. In Salute autorizza COROS / WHOOP a scrivere le metriche disponibili. Apple Watch registra direttamente. Scegli una sola fonte per metrica; non sommare fonti sovrapposte.
2. In Comandi Rapidi crea un comando chiamato esattamente Ghisa Salute. Conserva l'input del comando come variabile URL Ghisa (è l'indirizzo passato dal pulsante).
3. Cerca campioni Salute del giorno scelto (ad esempio ieri, giorno completo), filtrando per fonte quando disponibile. Calcola HRV media in ms, FC a riposo media in bpm, energia attiva totale in kcal; per il sonno usa solo intervalli effettivamente dormiti, senza duplicare stadi o intervalli sovrapposti. Ometti le metriche mancanti o non aggregabili. Non mescolare metodi HRV diversi. Per una prima prova usa una sola metrica.
4. Crea un Dizionario con data (formato yyyy-MM-dd), fonte e le chiavi numeriche sleep, hrv, rhr, kcal, rec (facoltativa, solo se disponibile). Vedi sonno-esempio.json per il nuovo formato; non importare dati dimostrativi come reali. Puoi aggiungere un dizionario fonti con la fonte per ciascuna metrica.
5. Converti il dizionario in testo JSON. Salvalo anche in iCloud Drive/Ghisa/salute.json (sostituisci il file). Per il ritorno diretto: codifica URL il testo JSON, componi un testo con URL Ghisa seguito da #salute= e dal JSON codificato; usa Apri URL. Il frammento non viene inviato al server HTTP; viene rimosso dall'app dopo la lettura. Non condividere il link contenente dati sanitari.
6. In Ghisa > Salute premi Avvia Comando Rapido. Verifica le autorizzazioni e che il check-in appaia. Safari potrebbe aprire una copia separata dalla PWA installata: verifica dove vengono salvati i dati. In quel caso usa il file iCloud o incolla il JSON nella PWA.
7. Per l'esportazione programmata crea un'automazione personale giornaliera, ad esempio 07:00, esegui subito se disponibile. Se non c'è input URL, il comando deve solo salvare il file (aggiungi una condizione prima di Apri URL). Verifica a telefono bloccato: alcune azioni possono richiedere sblocco o autorizzazione.

## Mac e iCloud
Salute > seleziona il JSON da iCloud Drive. L'app non può leggere iCloud in background. Per trasferire tutto lo storico usa il backup completo, evitando modifiche contemporanee su due copie. Nessuna sincronizzazione bidirezionale automatica. Il comando non è fornito come file installabile e va configurato sul telefono. Non è previsto accesso diretto HealthKit o importazione dei workout in questa versione. WHOOP richiede il suo abbonamento separato.

## Verifiche
Sintassi JavaScript verificata; test su Safari e Comandi Rapidi reali ancora necessari. I suggerimenti di recupero non sono clinici. Conserva backup regolari.

## Sonno grezzo (2.4)
Invia un dizionario con data del risveglio, fonte, inizio_notte, fine_notte e sonno (lista di dizionari con inizio, fine, fase, fonte). Usa date ISO 8601 con fuso orario. Scegli una finestra notturna esplicita, per esempio dalle 20 del giorno precedente alle 12 del giorno del risveglio, adattandola alle abitudini. Non sommare le durate in Comandi Rapidi. GHISA ritaglia gli intervalli alla finestra, esclude veglia e a letto, unisce gli intervalli di sonno sovrapposti e rifiuta fasi sconosciute o fonti multiple dichiarate. In caso di conflitti fra veglia e sonno, prevale il campione di sonno: non replica necessariamente l'algoritmo Apple. Il formato precedente resta supportato. Il file sonno-esempio.json contiene dati sintetici per test, non dati reali: risultato atteso 6h56. Non importarlo nello storico reale.

## Icona bumper
Pubblica tutti i file nello stesso percorso. Esporta un backup prima di rimuovere o reinstallare una web app: Safari potrebbe conservare la vecchia icona e la reinstallazione potrebbe separare o cancellare i dati locali.


## Importazione campioni COROS (2.4)

Nella scheda Salute puoi incollare direttamente più oggetti JSON separati da righe vuote, con `inizio`, `fine`, `fase` e `minuti` esportati da Comandi Rapidi. GHISA converte le date italiane, conserva i campioni e calcola il sonno unendo intervalli sovrapposti; gli episodi inferiori a 60 minuti restano nei campioni ma non vengono conteggiati come sonno notturno.


## Correzione 2.4.1

- I campioni COROS con durata zero (per esempio una fase Veglia con inizio e fine uguali) vengono conservati ma ignorati nel calcolo degli intervalli: non bloccano più l'importazione.
- Se l'importazione fallisce, il testo incollato resta nel campo e viene mostrato il messaggio d'errore, così non occorre ricopiarlo.
- L'importazione Salute aggiorna solo i dati salute e non modifica schede o allenamenti.
