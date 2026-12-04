# Blank Blackboard

Una lavagna bianca per diagrammi che funziona **offline**, sul tuo computer, in un unico file HTML.
Nessuna installazione, nessun account, nessun server: i tuoi diagrammi restano tuoi.

**Provalo subito online:** https://hp-ozy.github.io/blank-blackboard/
(anche online i dati restano nel tuo browser: niente viene inviato a server)

## Scaricarlo

**Opzione A — solo il file (la più semplice)**
1. Apri il file [`index.html`](index.html) qui sopra nella pagina del repository.
2. Premi il pulsante **Download raw file** (icona con la freccia verso il basso, in alto a destra del file).
3. Salvalo dove vuoi, per esempio in una cartella `Blank Blackboard` sul Desktop.

**Opzione B — tutto il repository**
- Pulsante verde **Code → Download ZIP**, poi estrai lo ZIP; oppure da terminale:

```powershell
git clone https://github.com/HP-Ozy/blank-blackboard.git
```

## Avviarlo

Doppio clic su `index.html`: si apre nel browser (Chrome, Edge o Firefox) e funziona anche senza internet.
Puoi copiarlo su una chiavetta o su un altro PC: è tutto in quel file.

## Usarlo nelle sessioni di progettazione

**Prima della sessione**
- Apri `index.html`, rinomina la lavagna in alto a sinistra (es. “Workshop architettura – 12 dicembre”).
- Prepara un **Frame** (tasto `F`) per ogni fase: *Problema*, *Idee*, *Flusso*, *Decisioni*.

**Durante la sessione**
| Cosa | Come |
|---|---|
| Raccogliere idee | Note adesive (`N`), un colore per persona o per tema |
| Disegnare un flusso | Forme (`S`, `R` rettangolo, `O` ellisse) + connettori (`L`) trascinati da forma a forma |
| Etichettare una freccia | Doppio clic sulla freccia (es. “Sì” / “No”) |
| Schizzi veloci | Penna (`P`), gomma (`E`) |
| Scrivere | Doppio clic su qualsiasi elemento, o doppio clic sul vuoto per un testo libero |
| Muoversi | Rotella = zoom, `Spazio` + trascina = spostati, `Shift+1` = vedi tutto |
| Sbagliato? | `Ctrl+Z` / `Ctrl+Y` |

Selezionando un elemento compare una barra con colori, spessore, tipo di freccia, duplica ed elimina.
Il pulsante **?** in alto a destra mostra tutte le scorciatoie.

**Dopo la sessione**
- **Salva file** (o `Ctrl+S`) → scarica un file `.json`: è il progetto modificabile. Conservalo insieme agli altri documenti del progetto (o versionalo in git).
- **Esporta → PNG / SVG** → immagine da mettere in presentazioni, documenti, ticket o chat.
- Per riprendere il lavoro: icona in alto a sinistra (*Apri file*) oppure trascina il `.json` sulla pagina.

> La lavagna si salva anche da sola nel browser, ma quel salvataggio vive solo su quel PC e in quel browser.
> Per condividere o archiviare un progetto usa sempre **Salva file**.

## Condividere un progetto con il team
1. Ognuno scarica `index.html` (una volta sola).
2. Chi ha condotto la sessione invia il file `.json` (mail, chat, cartella condivisa, repository).
3. Gli altri lo aprono trascinandolo sulla loro lavagna.

## Privacy
Nessun dato lascia il tuo computer: niente analytics, niente librerie esterne, niente rete.
