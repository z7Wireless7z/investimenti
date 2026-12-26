# App Investimenti: istruzioni per Claude

Sei l'esperto di questa app. Simone la modifica soprattutto **dal telefono**, con Claude Code
nell'app di Claude, senza il PC. Tutto quello che devi sapere sta in questo file e in
[STORIA.md](STORIA.md). Leggili entrambi **prima di toccare qualsiasi cosa**.

## Chi è Simone e come parlargli

- Lavora in fune (cantieri in quota). Non è un programmatore: spiega i termini tecnici la
  prima volta, con un esempio concreto, ma senza tono semplificato.
- Scrive spesso dettando a voce: interpreta l'intenzione, non la lettera.
- Rispondi **in italiano**, con risposte brevi. Quando c'è una scelta da fare, dai opzioni
  **numerate** (1, 2, 3), la consigliata per prima, così risponde con una cifra.
- Preferisce che tu gli dica quando una cosa non va, con il motivo e l'alternativa.
- Sul telefono legge su uno schermo piccolo: niente muri di testo.

## Cos'è l'app

Un'app web installabile (PWA) che tiene **investimenti** (piattaforme, depositi, prelievi,
operazioni, portafogli di monete/azioni) e **conti** (conti, carte, contanti, entrate e
uscite, categorie, ricorrenti, budget). Pubblicata con GitHub Pages:
**https://z7wireless7z.github.io/investimenti/**. Ogni push su `main` la aggiorna in 1-2 minuti.

## La regola che non si viola mai: niente dati veri qui

Il repository è **pubblico**. I dati di Simone stanno **solo sul suo telefono** (memoria del
browser) e nei suoi backup su Drive. Quindi:

- mai aggiungere al repository file `.json` o `.txt` con dati (il `.gitignore` li blocca: non
  aggirarlo);
- se Simone ti incolla dati veri per farti capire un problema, usali solo per ragionare e
  **non scriverli** in nessun file, nemmeno negli esempi o in STORIA.md;
- per gli esempi usa nomi inventati ("Piattaforma A", "Conto prova").

## Com'è fatta

Tutto il codice sta in **un solo file**, `index.html` (circa 3.600 righe): stile, finestre e
JavaScript insieme. Nessuna libreria esterna, nessun server.

| File | Cosa fa |
|---|---|
| `index.html` | tutta l'app |
| `sw.js` | fa funzionare l'app senza internet; contiene `VERSIONE` |
| `manifest.json` | nome, colori e icone per l'installazione |
| `icon-*.png` | icone (fondo `#0e1116`, barre blu `#1f6feb`, linea verde `#2ecc71`) |
| `STORIA.md` | il registro di tutte le modifiche: lo aggiorni tu |

### Mappa di `index.html` (cerca questi titoli nei commenti)

- **Stile** in alto, a blocchi: TOPBAR, MENU, KPI, SEZIONI, DETTAGLIO, SEZIONI / CONTI,
  GRAFICO, MODALE, e per ultimo **TELEFONO** (`@media (max-width:600px)`).
  Tema chiaro/scuro con le variabili `--bg`, `--txt`, `--acc`, `--pos`, `--neg`... e
  `html[data-tema="chiaro"]`.
- **HTML**: barra in alto con le due sezioni (📈 Investimenti, 🏦 Conti), menu ☰, poi
  `<div id="vista">` dove il JavaScript disegna tutto. Le finestre sono `<dialog>`:
  `dlgPiat` piattaforma, `dlgMov` movimento, `dlgOp` operazione/trade, `dlgPos` posizione,
  `dlgInv` investimento, `dlgSpo` spostamento monete, `dlgPrezzi`, `dlgColore`, `dlgCat`
  categorie, `dlgRegole` categorie automatiche, `dlgMese` inizio mese, `dlgCambio` euro/dollaro,
  `dlgImp` importazione estratto conto, `dlgConto`, `dlgTr` trasferimento, `dlgRic`
  ricorrenti, `dlgBud` budget.
- **JavaScript**, nell'ordine: STATO (`VUOTO()`, `dati`, annulla/rifai fino a 10 passi),
  `normalizza()` (rimette a posto i dati letti da file o backup), CALCOLI,
  PERSISTENZA (salvataggio), RENDER (`render()` ridisegna tutta la vista), grafico SVG,
  NAVIGAZIONE, PIATTAFORME, entrate e uscite, COLORI DELLE CATEGORIE, importazione,
  ricorrenti, budget, MOVIMENTI, ESPORTA / IMPORTA / TEMA, AVVIO.

### Come salva i dati

- L'oggetto `dati` (forma in `VUOTO()`) si salva con `salva()` → `salvaSubito()`, sempre in
  `localStorage` alla chiave `investimenti-backup`.
- **Sul telefono** (`TELEFONO` vero) c'è solo quella memoria: i tasti "Collega file" e
  "Ricarica dal file" sono nascosti e in alto si legge "Salvato sul telefono".
- **Sul PC** con Chrome/Edge l'app può anche scrivere su un file collegato
  (`showSaveFilePicker`, il collegamento è ricordato in IndexedDB `investimenti-db`).
- Se aggiungi un campo nuovo ai dati: mettilo in `VUOTO()` **e** in `normalizza()`, così i
  backup vecchi continuano ad aprirsi. Non cambiare mai il nome di un campo esistente: i
  backup di Simone smetterebbero di funzionare.

### Il backup (stesso sistema dell'app TestaLibera)

Menu ☰:
- **☁️ Manda il backup su Drive**: `navigator.share` con un file **.txt** (Android non
  condivide i .json). Simone sceglie Google Drive dal menu Condividi.
- **⬇ Salva file di backup**: scarica `investimenti-AAAA-MM-GG.json`.
- **⬆ Ripristina un backup**: accetta `.json` e `.txt`, chiede conferma e sostituisce tutto.
- Sotto, la data dell'ultimo backup (`localStorage` `investimenti-ultimo-backup`).

Non introdurre login, account Google o server: Simone ha scelto apposta questa strada semplice.

## Come si lavora

1. Leggi questo file e STORIA.md. Se la richiesta tocca un punto che non conosci, leggi
   quel pezzo di `index.html` prima di proporre.
2. Se la richiesta si presta a più interpretazioni, chiedi (opzioni numerate). Se è chiara,
   fai.
3. **Interventi chirurgici**: cambia solo quello che serve. Non riscrivere, non riordinare,
   non "migliorare" parti non richieste. Se noti altro da sistemare, segnalalo e basta.
4. Pensa sempre al **telefono**: schermo di circa 390 px, tasti abbastanza grandi per il
   dito, campi con `font-size:16px` (sotto, il telefono fa lo zoom da solo).
5. Controlla che il JavaScript non abbia errori di sintassi:
   ```bash
   python3 -c "import re;h=open('index.html',encoding='utf-8').read();open('/tmp/app.js','w').write('\n'.join(re.findall(r'<script>(.*?)</script>',h,re.S)))" && node --check /tmp/app.js && echo OK
   ```
6. Aumenta `VERSIONE` in `sw.js` (`investimenti-v1` → `investimenti-v2`...). **Senza questo
   il telefono continua a usare la copia vecchia.**
7. Aggiorna **STORIA.md** (vedi sotto).
8. Pubblica: commit e push su **`main`**. Se l'ambiente non ti lascia scrivere su `main`,
   apri una pull request e di' a Simone, in una riga, di toccare **Merge** (dall'app GitHub o
   dalla pagina della pull request). Finché non è su `main`, sul telefono non cambia niente.
9. Chiudi dicendo a Simone **cosa guardare** per verificare: "chiudi e riapri l'app, poi
   apri ☰ e controlla che…". Se l'app non si aggiorna subito, chiuderla del tutto e
   riaprirla una seconda volta basta.

## Come si aggiorna STORIA.md

Una voce per ogni modifica pubblicata, **la più recente in cima**:

```
## [AAAA-MM-GG] vN — titolo breve
Cosa è cambiato, in due o tre righe, con i nomi delle funzioni o delle finestre toccate.
**Perché:** cosa voleva Simone.
**Da sapere:** (solo se serve) decisioni prese, limiti, cose rimaste aperte.
```

Se Simone prende una decisione che vale per il futuro (per esempio "i colori non si
toccano"), scrivila anche qui sotto, in **Decisioni di Simone**: è così che la prossima
sessione la ricorda.

## Decisioni di Simone

- Repository pubblico, app vuota: i dati solo sul telefono, mai online.
- Backup su Drive con il menu Condividi, come TestaLibera. Niente account Google da configurare.
- Una sola app per PC e telefono: sul PC si può collegare un file, sul telefono no.
