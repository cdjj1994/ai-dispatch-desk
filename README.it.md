[中文](README.md) · [English](README.en.md)

⚠ Questa traduzione riflette in parte una versione precedente. Stato attuale: v1.3, in sviluppo attivo — vedi il README in cinese semplificato.


<p align="center">
  <img src="logo-full.png" alt="AI Dispatch Desk" width="640">
</p>

# AI Dispatch Desk

**Trasforma un gruppo di IA nella tua squadra.**

AI Dispatch Desk è un «integratore di banchi di lavoro»: riunisce i grandi modelli di diversi fornitori in un unico spazio, dove assegni loro i compiti, stabilisci le regole, controlli il libro dei conti e consulti i riepiloghi — come guidare una squadra. Tu dici solo quale risultato vuoi; assegnazione, coordinamento, staffette e accettazione li gestisce il banco.

- **Neutrale**: non è legato ad alcun fornitore di modelli — usa chi è più forte, o chi costa meno
- **Senza sforzo**: un unico punto di accesso per tutti i modelli, senza passare da un prodotto all'altro
- **I tuoi dati non lasciano la tua macchina**: tutti i dati sono conservati solo in locale, mai nel cloud

## Come aprirlo

Questo repository pubblica un **front-end in un unico file**: scarica [`index.html`](index.html) e aprilo direttamente nel browser.

- Senza registrazione, senza attivazione, senza cloud
- Non serve installazione, né build, né server
- Tutti i dati restano nella memoria locale del browser (localStorage / IndexedDB), e gli archivi possono essere esportati e importati

## Funzioni realizzate (edizione dimostrativa)

- **Spazi e membri**: più spazi del tutto indipendenti; membri e amministratori configurati per spazio; ogni membro ha nome account, ruolo e stato di attività
- **Tre modalità di assegnazione**: parallela, staffetta e arena sullo stesso compito; assegna con Invio; le schede dei compiti mostrano avanzamento, nuovo tentativo dopo un errore e interruzione
- **Regole di coordinamento**: assegnazione + conferma, priorità al tasso di successo, interruttore di discussione, blocco di presa in carico, e la decisione dell'amministratore è definitiva; le regole si possono attivare, disattivare e aggiungere
- **Passaggio automatico per quota**: quando un membro, a metà compito, urta un limite di quota o di velocità, il lavoro passa automaticamente al membro successivo della catena di riserva, portando con sé il compito originale e la parte già completata
- **Libro dei conti e registri**: ogni chiamata viene annotata; i registri delle chiamate e le schede di rendimento dei membri sono consultabili
- **Memoria e regole**: uno strato di memoria condivisa sincronizzato con tutti i membri; una panoramica delle regole, più le linee di base del banco (segnalare i fallimenti con onestà, approvazione preventiva per le azioni sensibili, dati solo in locale)
- **Abilità e connettori**: un catalogo di abilità con ricerca, categorie, installazione e disattivazione; un catalogo di connettori per gestire i collegamenti ai servizi esterni
- **Centro informazioni** (il pannello di ricerca della barra superiore): classifiche dei modelli (cinque classifiche + un grafico di andamento multilinea), novità dei fornitori, offerte ufficiali, suggerimenti di abilità, suggerimenti di regole e raccomandazioni di connettori
- **Fascia informativa in tempo reale**: una banda scorrevole nella barra del sottotitolo, con il modello che scegli (titoli seguiti / notizie in tempo reale / spenta)
- **Pagina visiva**: una mappa stellare dei membri e una riga di dati in tempo reale
- **Funzioni di supporto**: centro delle cose da fare, cassetta dei suggerimenti, modelli di compito, pannello di anteprima a destra, raccomandazione e collegamento di PC cloud, e avvisi sonori per quattro tipi di eventi
- **Procedura di primo avvio**: collega il tuo primo modello → test di connessione → raccomandazioni di primo avvio → scegli un amministratore → crea il tuo primo spazio; più una modalità visita interamente etichettata

## Sulla dimostrazione (da leggere prima)

Questo repository è un'**edizione dimostrativa front-end**, dichiarata con onestà:

- Le risposte dei modelli, l'esecuzione delle assegnazioni, i punteggi delle classifiche, le offerte, le quotazioni, gli stati di connessione e simili sono **dati dimostrativi**, contrassegnati come «demo» in tutta l'interfaccia
- Non è ancora collegato davvero all'API di alcun fornitore; la forma di collegamento prevista è l'«incorporamento» — il banco fa da ospite e avvia la CLI ufficiale o la versione web di ciascun fornitore, usando l'account proprio del cliente; la piattaforma non fa da tramite per il traffico e non conserva le chiavi nel cloud
- La voce «Controlla aggiornamenti» nelle impostazioni è un controllo dimostrativo e non è collegata ad alcuna fonte reale di aggiornamenti

Il confine tra funzioni definitive e comportamento dimostrativo è quello indicato nell'interfaccia; questo README non presenta come realizzate capacità che non lo sono.

## Note tecniche

- Un unico file HTML con tutto il CSS e il JavaScript, zero dipendenze, zero build
- Interfaccia scura; il linguaggio di design è «Whispering Radiance»: la luce segue il mouse, la selezione si mostra solo schiarendosi, senza cornici né blocchi di colore
- L'edizione desktop prevede di impacchettare lo stesso HTML con Electron per Windows / macOS

## Logo

<p>
  <img src="logo-icon.png" alt="Logo di AI Dispatch Desk" width="160">
</p>

Un logo in un solo tratto: una linea entra orizzontalmente da sinistra, percorre un cerchio intero ed esce a destra — assegnare è far scorrere tutte le capacità lungo un'unica linea.

---

AI Dispatch Desk è in sviluppo continuo, e questo repository viene aggiornato a ogni versione.
