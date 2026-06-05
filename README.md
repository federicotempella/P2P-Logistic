# Omnia Components S.r.l. — DT Platform

**Demo interattiva del portale P2P, Dogana Import e Supply Chain** per Omnia Components S.r.l.

🔗 **Live demo:** https://federicotempella.github.io/P2P-Logistic/omnia_platform_36.html

---

## Cos'è

Portale web single-file (HTML/CSS/JS puro, zero dipendenze) che simula una piattaforma digitale end-to-end per la gestione del ciclo passivo, dell'entrata merci, della dogana import e del portale fornitori. Costruito come demo funzionale per prospect e stakeholder interni.

## Moduli inclusi

| Modulo | Funzioni principali |
|---|---|
| **Control Tower** | Dashboard cross-processo, KPI globali, AI brief, anomalie attive |
| **Entrata Merci** | Dashboard DDT, OCR/ICR con confidence score, revisione e modifica manuale |
| **Ciclo P2P** | ODA, Conferme Ordine, DDT Inbound, Pre-Billing & Fatture, 3-Way Match, Scostamenti |
| **Dogana Import** | Spedizioni, Fatture Spedizionieri, Anagrafica Spedizionieri, Bot ADM & Log |
| **Portale Fornitori** | Dashboard, Ordini & Documenti, Compliance, Workflow Firma, Anagrafica |
| **Gestione** | Workflow, Archivio, Amministrazione utenti, Log Flussi, Report & Export |

## Funzionalità chiave

- **3-Way Match** ODA × DDT × Fattura con rilevamento delta e campi editabili
- **OCR/ICR simulato** con confidence scoring e revisione manuale campo per campo
- **Bot ADM** (SPID) per download automatico bollette doganali con log esecuzioni
- **Pannello dettaglio fascicolo doganale** con preview PDF simulata (Bolletta ADM + Fattura Spedizioniere), tab Ciclo e Audit Trail
- **AI Brief** contestuale su ogni sezione
- **Pre-Billing** con processo approvativo e match manuale ODA/DDT
- **Portale Fornitori** con gestione compliance documentale e workflow firma
- **Export Excel** e upload manuale documenti
- Integrazione mock **Business Central**

## Stack tecnico

```
HTML5 / CSS3 / JavaScript ES5+
Nessuna dipendenza esterna
Nessun build system
Single file: omnia_platform_30.html (~600KB)
```

## Avvio

```bash
# Nessuna installazione richiesta — apri il file nel browser
open omnia_platform_30.html

# Oppure serve con qualsiasi static server
python3 -m http.server 8080
# → http://localhost:8080/omnia_platform_30.html
```

## Deploy su GitHub Pages

```bash
git init
git add omnia_platform_30.html
git commit -m "feat: initial demo release"
git branch -M main
git remote add origin https://github.com/TUO_USERNAME/omnia-platform.git
git push -u origin main
# Abilita GitHub Pages → Settings → Pages → Source: main / root
```

La demo sarà disponibile a: `https://TUO_USERNAME.github.io/omnia-platform/omnia_platform_30.html`

## Struttura file

```
omnia_platform_30.html   ← tutto qui: markup, stili, logica JS, mock data
README.md
CHANGELOG.md
MANUALE_UTENTE.md
CLAUDE_PROJECT.md
```

## Versioning

Il file viene versionato con numerazione progressiva (`omnia_platform_XX.html`). Vedi `CHANGELOG.md` per il dettaglio delle modifiche per versione.

## Note

Tutti i dati (spedizioni, ordini, fornitori, fatture) sono mock embedded nel file. Nessuna chiamata API reale. Il bot ADM, il portale Agenzia delle Dogane, Business Central e il Portale Fornitori sono simulati.

---

*Sviluppato con Claude (Anthropic) — iterazione conversazionale, nessun framework.*
