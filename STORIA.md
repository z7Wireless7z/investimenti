# Storia dell'app Investimenti

Tutte le modifiche, la più recente in cima. Come si scrive una voce: vedi [CLAUDE.md](CLAUDE.md).

---

## [2026-12-26] v1 — prima versione per il telefono
Partita dall'app che Simone usava sul PC (`.Investimenti APP.html`, che resta sul PC com'era).
Aggiunti: installazione come app (`manifest.json`, icone, `sw.js` per l'uso senza internet),
stile per schermi piccoli (blocco TELEFONO nello stile), costante `TELEFONO` che sul telefono
nasconde "Collega file" e "Ricarica dal file" e mostra "Salvato sul telefono".
Menu ☰: "☁️ Manda il backup su Drive" (`btnCondividi`, file .txt), "⬇ Salva file di backup",
"⬆ Ripristina un backup" (accetta .json e .txt), data dell'ultimo backup (`ultimoBackup`).
**Perché:** Simone voleva l'app sul telefono, pubblica ma vuota, con i suoi dati solo in locale
e il backup su Drive come TestaLibera.
**Da sapere:** i dati di Simone sono entrati nel telefono con "Ripristina un backup", partendo
dal file esportato dal PC. Il PC e il telefono non si sincronizzano da soli.
