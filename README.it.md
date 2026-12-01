# RcVault

[#rcvault](#rcvault)

[English](https://github.com/MrGodLink/RcVault/blob/main/README.md) | **Italiano**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/MrGodLink/RcVault/blob/main/LICENSE) [![Version](https://img.shields.io/badge/version-1.1.1-green)](#) [![Platform](https://img.shields.io/badge/Platform-Browser%20%2F%20Chrome%2FEdge-blue)](#)

**I tuoi documenti, crittografati sul tuo disco: da nessun'altra parte.** RcVault è un archivio di documenti protetto da password che funziona interamente all'interno del tuo browser: nessun account, nessun server, nessun cloud. Seleziona una cartella, imposta una password e ogni file che aggiungerai verrà crittografato con AES-256-GCM prima ancora di essere salvato sul disco.

---

## Panoramica

[#overview](#overview)

RcVault trasforma qualsiasi cartella del tuo computer in un archivio crittografato. Sei tu a scegliere la cartella e a impostare la password; da quel momento in poi, ogni documento — contratti, scansioni, note, fogli di calcolo, qualsiasi cosa — viene archiviato come un file `.enc` illeggibile. Solo la tua password può riportarlo al documento originale, all'interno dell'applicazione.

## Caratteristiche

[#features](#features)

- **Crittografia solida e moderna** — ogni documento viene crittografato utilizzando AES-256-GCM; la tua password non lascia mai il tuo dispositivo e viene trasformata in una chiave di crittografia tramite PBKDF2-SHA256 con un elevato numero di iterazioni, rendendo di fatto impraticabile un attacco di tipo "brute-force".
- **Completamente locale** — tu scegli la cartella e l'applicazione vi scrive direttamente, sfruttando le funzionalità native di accesso ai file del tuo browser. Nessun caricamento, nessun account, nessun server, nessuna telemetria. RcVault funziona anche se il tuo computer è offline. - **Zero-knowledge autentico** — RcVault non memorizza mai la tua password da nessuna parte; non esiste una funzione "password dimenticata", poiché non c'è alcun server in grado di reimpostarla per te. La tua password è l'unica chiave: custodiscila con cura.
- **Organizzazione flessibile** — utilizza tag e cartelle a tuo piacimento; sfrutta la ricerca testuale istantanea su nomi, note e tag.
- **Anteprima di quasi ogni tipo di file, senza decifrare nulla sul disco** — immagini, PDF, file audio e video, così come documenti di testo e codice, possono essere visualizzati direttamente nell'app. Anche i documenti Office e i fogli di calcolo — sia nei formati moderni (`.docx`, `.xlsx`, `.pptx`, `.odt`, `.ods`, `.odp`) che in quelli meno recenti (`.doc`, `.xls`, `.ppt`, `.rtf`) — mostrano il loro contenuto testuale all'istante, senza bisogno di avere Word o Excel installati.
- **Gestione tramite file unico** — esporta l'intero archivio (vault) in un unico file portatile `.vault`, utile per il backup o per trasferirlo su un altro computer; puoi importarlo nuovamente con pochi clic.
- **Cambio password istantaneo** — la modifica della password comporta solo il re-cifratura della chiave di accesso, non dei singoli documenti; l'operazione è quindi immediata, anche nel caso di archivi molto voluminosi.
- **Interfaccia bilingue** — disponibile in inglese e italiano; si adatta automaticamente alla lingua del tuo sistema, ma può essere cambiata in qualsiasi momento dall'interno dell'app.
- **Nessuna installazione richiesta** — RcVault consiste in un singolo file HTML. Aprilo nel tuo browser e sei pronto a iniziare.

## Requisiti

[#requisiti](#requisiti)

- Un **browser basato su Chromium** recente — Chrome o Edge versione 110 o successiva. RcVault utilizza la *File System Access API* per leggere e scrivere direttamente nella tua cartella; al momento, questa funzionalità è supportata solo dai browser citati.
- La pagina deve essere aperta tramite `http://localhost` oppure `https://` (è sufficiente utilizzare un semplice server locale); l'apertura diretta del file (tramite protocollo `file://`) non è consentita dal browser per questa specifica API.
- Nient'altro: nessuna installazione, nessuna dipendenza, nessun account richiesto. ## Installazione

[#installation](#installation)

```
git clone https://github.com/MrGodLink/RcVault.git
```

Esegui il contenuto della cartella tramite un server statico locale, ad esempio:

```
npx serve RcVault
```

oppure

```
python3 -m http.server --directory RcVault
```

Dopodiché, apri l'indirizzo indicato (ad es. `http://localhost:3000`) in Chrome o Edge e carica il file `rcvault.html`.

> Puoi anche inserire `rcvault.html` su un sito web personale o su un server interno: qualsiasi posizione accessibile tramite `https://` funzionerà esattamente come `localhost`.

## Utilizzo

[#usage](#usage)

1. **Crea un archivio (vault)** — seleziona una cartella vuota (o già esistente) sul tuo disco e imposta una password. RcVault ricorderà la cartella per le sessioni successive, ma non memorizzerà mai la password.
2. **Aggiungi documenti** — trascina i file o selezionali dal tuo dispositivo; puoi aggiungere, facoltativamente, una cartella, tag e note. Ogni elemento viene crittografato prima di essere salvato.
3. **Trova rapidamente i tuoi file** — filtra per cartella o tag tramite la barra laterale, oppure utilizza la barra di ricerca.
4. **Apri, visualizza in anteprima, scarica** — clicca su un documento per visualizzarlo in anteprima all'interno dell'applicazione, scaricare il file originale o modificarne il nome, la cartella di appartenenza, i tag e le note.
5. **Effettua un backup** — usa la funzione *Esporta archivio* (Export vault) per salvare tutto in un unico file `.vault`; la funzione *Importa archivio* (Import vault) ti permette di ripristinare i dati in una cartella su qualsiasi computer.
6. **Blocca l'archivio** — l'archivio si blocca automaticamente dopo un periodo di inattività; in alternativa, puoi bloccarlo manualmente in qualsiasi momento dal menu.

## Limitazioni

[#limitations](#limitations)

- Non è previsto alcun tipo di recupero password. Se la password viene smarrita, i documenti non possono più essere decifrati: è una scelta progettuale precisa.
- Per la funzionalità di accesso alle cartelle è richiesto un browser basato su Chromium (come Chrome o Edge); al momento, RcVault non è utilizzabile con altri browser.
- Le anteprime sono in sola lettura: per modificare un documento, è necessario scaricarlo, apportare le modifiche e caricare nuovamente la nuova versione.
- L'anteprima di file di grandi dimensioni richiede più tempo, poiché l'intero file deve essere prima decifrato nella memoria.

## Privacy e utilizzo responsabile

[#privacy-and-responsible-use](#privacy-and-responsible-use)

- RcVault non effettua alcuna richiesta di rete: nessun dato viene caricato, tracciato o inviato altrove. L'intero processo avviene esclusivamente tra il browser e la cartella selezionata.
- Si tratta di un progetto indipendente, non affiliato né approvato da Google, Microsoft o da alcuno dei produttori dei browser richiesti per il suo funzionamento.

## Altri progetti dello stesso autore

[#more-from-the-same-author](#more-from-the-same-author)

| Progetto | Descrizione |
| --- | --- |
| [RcDesign](https://github.com/MrGodLink/RcDesign) | Un unico motore, quattordici stili di interfaccia (UI) e nessuna modifica al markup: cambia l'aspetto di un'intera pagina agendo su un solo attributo. |
| [RCVPlayer](https://github.com/MrGodLink/RCVPlayer) | Un eccellente lettore multimediale autonomo per Linux, dotato di equalizzatore integrato ed effetti audio spaziali. |
| [MIDI Studio](https://github.com/MrGodLink/MIDI-Studio) | Un lettore MIDI e convertitore da MIDI a MP3 per Linux, che offre il controllo completo sul sintetizzatore e consente l'esportazione in alta qualità. |
| [Claude Token Meter](https://github.com/MrGodLink/Claude-Token-Meter) | Una barra composta da 10 quadrati colorati che indica quanto contesto è ancora disponibile nella conversazione con Claude. |
| [Claude Token Saver](https://github.com/MrGodLink/Claude-Token-Saver) | Rende le risposte di Claude più concise e migliora la gestione delle conversazioni lunghe, consentendo di consumare meno token. |

## Crediti

[#credits](#credits)

Creato da **Raffaele Catapano** — [github.com/MrGodLink](https://github.com/MrGodLink)

In caso di riutilizzo, modifica o ridistribuzione di questo progetto, si prega di mantenere l'avviso di copyright e di attribuire il merito all'autore originale, come previsto dalla licenza MIT.

Segnalazioni di bug e suggerimenti sono i benvenuti nell'[issue tracker](https://github.com/MrGodLink/RcVault/issues).

## Licenza

[#license](#license)

Rilasciato sotto licenza MIT — consultare il file [LICENSE](https://github.com/MrGodLink/RcVault/blob/main/LICENSE).
