# Agent Command Center 👻

Dashboard dark mode per la gestione del sistema di agenti automatizzati a 8 fasi.

## Overview

Questo progetto implementa un centro di comando per orchestrare agenti AI distribuiti su 8 fasi operative (Fase 1-8), dal market hunting al deploy e marketing.

## Quick Start

1. **Clona il repository:**
   ```bash
   git clone <repo-url>
   cd agent-command-center
   ```

2. **Apri il dashboard:**
   ```bash
   # Metodo 1: Apri direttamente nel browser
   open dashboard.html

   # Metodo 2: Server locale Python
   python3 -m http.server 8080
   # Visita http://localhost:8080/dashboard.html
   ```

3. **Nessuna dipendenza richiesta** — il dashboard funziona interamente nel browser con dati mock.

## Caratteristiche

- **Single-file**: tutto in `dashboard.html` (HTML + CSS + JS)
- **Zero framework**: vanilla JavaScript, nessun build step
- **Responsive**: 3-col desktop → 2-col tablet → 1-col mobile
- **Mock data**: agenti, task, deliverables e logs precaricati
- **Comandi veloci**: `/fase X project` per cambiare fase
- **Modal preview**: click sui deliverables per preview (primi 50 caratteri)
- **Auto-save notes**: LocalStorage per le note personali
- **Storage alerts**: warning visivo se <20% spazio libero

## Palette Colori

| Variabile | Hex | Uso |
|-----------|-----|-----|
| `--accent-success` | `#10B981` | Online, completato, go |
| `--accent-warning` | `#F59E0B` | Warning, attenzione |
| `--accent-critical` | `#EF4444` | Errore, critico |
| `--accent-info` | `#3B82F6` | Info, working, CTAs |

## Comandi Disponibili

| Comando | Descrizione |
|---------|-------------|
| `/fase <n> <progetto>` | Attiva la fase N per il progetto specificato |
| `/status` | Mostra agenti attualmente in working state |
| `/help` | Elenco comandi |

## File Structure

```
agent-command-center/
├── dashboard.html          # Dashboard principale (single-file)
├── README.md               # Questo file
├── MANUAL.md               # Documentazione tecnica dettagliata
├── docs/
│   ├── PRD.md              # Product Requirements Document
│   ├── market-report-*.md   # Report ricerca mercato
│   ├── QA-REPORT.md         # Report QA e sicurezza
│   ├── outreach-messages.md # Template outreach
│   └── social-content.md    # Contenuti social
```

## Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Licenza

MIT — vedi file LICENSE per dettagli.

---

Built with 👻 by MindScript
