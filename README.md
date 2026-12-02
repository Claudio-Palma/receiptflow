# ReceiptFlow

Archivio intelligente di scontrini su Microsoft Azure.
Progetto individuale per il corso di **Cloud Computing 2026/27** – Università di Salerno.

> Stato: **in sviluppo**. Le sezioni segnate "(da completare)" verranno aggiornate con il codice.

## Idea

Tenere traccia degli scontrini è noioso: i dati vanno ricopiati a mano.
ReceiptFlow permette di caricare la foto (o il PDF) di uno scontrino e ottiene
automaticamente negozio, data, totale, imposta e righe di acquisto, che vengono
salvati in un archivio consultabile con riepiloghi per mese e per negozio.

## Funzionalità

- Caricamento di uno scontrino (immagine o PDF) da browser
- Estrazione automatica dei dati tramite intelligenza artificiale
- Archivio con ricerca e filtri per data e negozio
- Correzione manuale dei dati estratti
- Riepilogo delle spese per mese e per negozio
- Visualizzazione dell'immagine originale tramite link temporaneo (SAS)

## Architettura

```
Utente
  │
  ▼
App Service (web + API)
  │ upload
  ▼
Blob Storage  ──(evento: nuovo blob)──►  Azure Function
 (container "scontrini")                      │
                                              ▼
                                  Document Intelligence
                                   (modello prebuilt-receipt)
                                              │ dati estratti
                                              ▼
                                         Cosmos DB  ◄── lettura ── App Service

Application Insights: log e telemetria di App Service e Function
```

L'analisi è **asincrona**: il caricamento risponde subito all'utente e l'elaborazione
parte da sola in background.

## Servizi Azure utilizzati

| Servizio | Ruolo nel progetto |
|---|---|
| App Service | Applicazione web e API di upload/consultazione |
| Blob Storage | Conserva gli scontrini originali; accesso tramite link SAS temporanei |
| Azure Functions (blob trigger) | Si attiva a ogni nuovo file e avvia l'analisi |
| AI Document Intelligence | Estrae i campi dallo scontrino (prebuilt-receipt) |
| Cosmos DB (API NoSQL) | Archivio dei dati estratti e delle correzioni |
| Application Insights | Monitoraggio e diagnostica |

## Struttura del repository (prevista)

```
/web         applicazione web e API (App Service)
/functions   Azure Function con blob trigger
/docs        schemi e immagini dell'architettura
.env.example variabili d'ambiente richieste (valori di esempio)
```

## Requisiti

- Sottoscrizione Azure (Azure for Students)
- Azure CLI
- (da completare: versione del runtime e strumenti)

## Configurazione

Le chiavi **non** sono nel repository. Copia `.env.example` in `.env`
(ignorato da git) e inserisci i tuoi valori, oppure impostali come
*
