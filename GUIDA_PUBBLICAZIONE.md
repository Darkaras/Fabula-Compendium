# Come pubblicare il Compendio degli Eroi su GitHub

Questa cartella contiene il sito pronto: tre pagine, il manifest dell'app, il service worker e le icone.
Si carica così com'è su GitHub, si accende GitHub Pages e da lì si installa sul telefono come app.

## I file

| File | Cos'è |
|---|---|
| `index.html` | Compendio degli Eroi (giocatori) |
| `gm.html` | Compendio del Game Master |
| `schede.html` | Schede degli Eroi |
| `manifest.webmanifest` | nome, colori e icone dell'app |
| `sw.js` | service worker: tiene le pagine sul telefono per l'uso offline |
| `icona-192.png`, `icona-512.png`, `icona-maskable-512.png`, `apple-touch-icon.png` | icone (cristallo viola) |
| `README.md` | presentazione del repository, con licenza e avvisi |
| `GUIDA_PUBBLICAZIONE.md` | questa guida (puoi caricarla o no, non cambia nulla) |

---

## 1. Crea il repository

1. Vai su github.com, accedi e premi **New** (oppure «+» → *New repository*).
2. Nome: per esempio **`compendio-eroi`**.
   Non usare «Fabula» nel nome: la licenza non permette di metterlo nel titolo di un'opera pubblicata.
3. Visibilità: **Public**. Con l'account gratuito GitHub Pages funziona solo sui repository pubblici, e il sito è comunque pubblico.
4. Non spuntare nulla (né README, né licenza, né .gitignore) e premi **Create repository**.

## 2. Carica i file

1. Nella pagina del repository vuoto premi **uploading an existing file**.
2. Apri questa cartella sul computer, **seleziona tutti i file** (Ctrl+A) e trascinali nella pagina.
   Devono stare **nella radice** del repository, non dentro una sottocartella.
3. In basso premi **Commit changes**.

## 3. Accendi GitHub Pages

1. Nel repository vai su **Settings → Pages**.
2. In *Build and deployment*: Source **Deploy from a branch**, Branch **main**, cartella **/ (root)** → **Save**.
3. Dopo uno o due minuti, in cima alla pagina compare l'indirizzo:
   `https://<tuo-nome-utente>.github.io/compendio-eroi/`

Le tre pagine sono:
- `…/compendio-eroi/` → Compendio degli Eroi
- `…/compendio-eroi/gm.html` → Compendio del GM
- `…/compendio-eroi/schede.html` → Schede degli Eroi

Il pulsante tondo **⇄** in basso a sinistra passa da una all'altra.
Le pagine hanno l'istruzione *noindex*, quindi i motori di ricerca non le elencano: le trova solo chi ha il link.

## 4. Installala come app

- **Android (Chrome):** apri l'indirizzo → menu ⋮ → **Installa app** (o «Aggiungi a schermata Home»).
- **iPhone (Safari):** apri l'indirizzo → Condividi → **Aggiungi alla schermata Home**.
- **Computer (Chrome/Edge):** l'icona di installazione nella barra dell'indirizzo.

Dopo la prima apertura funziona anche **senza rete**.

## 5. Porta le tue note e le schede nell'app

Le note (il testo dei manuali incollato da te) e i personaggi **non sono nei file del sito**: stanno nel browser di chi usa la pagina.
Per spostarli dagli artifact di Claude all'app:

1. Negli artifact su Claude:
   - Compendio degli Eroi → **Note e backup → Salva le note in un file**
   - Compendio del GM → **Note e backup → Salva le note in un file** (comprende anche PNG salvati, diario, gruppo e strumenti)
   - Schede degli Eroi → **Altro → Salva le schede in un file**
2. Nell'app, sullo stesso telefono o computer:
   - nel Compendio degli Eroi o in quello del GM → **Note e backup → Importa le note da file** (le note sono condivise da tutte e tre le pagine, quindi basta importarle una volta per file);
   - nelle Schede → **Altro → Importa da file (schede o note)**.

Le tre pagine stanno sullo stesso sito, quindi qui il **pannello «Il gruppo»** del GM legge le schede da solo.
Su Claude invece ogni artifact ha la sua memoria: lì si usa **Schede → Altro → Invia il gruppo al GM** e poi **Campagna → Il gruppo → Importa il gruppo da file**.

### ⚠️ Mai caricare i backup su GitHub

I file `.json` dei backup contengono il testo dei manuali. **Non vanno mai nel repository**, perché GitHub Pages è pubblico.
Tienili in una cartella privata (per esempio su Drive, fuori dalla cartella GitHub).

Ogni dispositivo ha la sua memoria: per avere le note anche su un altro telefono, ripeti l'importazione lì.
Ogni tanto salva un backup nuovo, così non perdi niente se cancelli i dati del browser.

## 6. Aggiornare il sito

1. Quando ti preparo una versione nuova, nel repository premi **Add file → Upload files** e trascina i file nuovi:
   GitHub sostituisce quelli con lo stesso nome. **Commit changes**.
2. Dopo un minuto il sito è aggiornato. Sul telefono l'app scarica la versione nuova in sottofondo e la mostra
   **all'apertura successiva** (chiudila e riaprila). Le note e le schede restano.

Per rifare la cartella dai sorgenti: `python3 github/sito.py` (dopo aver ricostruito le tre pagine). Scrive tutto in `github/sito/`.

## 7. Se qualcosa non va

- **404 sull'indirizzo:** aspetta qualche minuto e controlla che i file siano nella radice e che Pages punti a *main* / *(root)*.
- **Non vedo le modifiche:** chiudi e riapri l'app una seconda volta; nel browser, ricarica con Ctrl+Shift+R.
- **Non compare «Installa app»:** serve l'indirizzo `https://…github.io/…` (non il file aperto dal disco).
- **Le note non ci sono:** le note dipendono dal browser e dal dispositivo; importale di nuovo dal backup.
