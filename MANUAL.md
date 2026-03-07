# Manuale d'Uso — Agent Command Center

## Installazione e Avvio

### Requisiti
- Browser moderno (Chrome 90+, Firefox 88+, Safari 14+, Edge 90+)
- Nessun server backend richiesto
- Zero dipendenze esterne ( Tailwind via CDN )

### Avvio Rapido
```bash
# Clona la repo
git clone <repository-url>
cd agent-command-center

# Apri nel browser
open dashboard.html        # macOS
xdg-open dashboard.html    # Linux
start dashboard.html       # Windows

# Oppure server locale (opzionale)
python3 -m http.server 8080
# http://localhost:8080/dashboard.html
```

---

## Interfaccia Utente

### Layout Responsive

| Breakpoint | Colonne | Layout Grid |
|------------|---------|-------------|
| Desktop (>1024px) | 3 colonne | tasks agents deliverables / commandbox commandbox logs / storage storage storage |
| Tablet (768-1024px) | 2 colonne | tasks agents / deliverables deliverables / commandbox logs / storage storage |
| Mobile (<768px) | 1 colonna | tasks → agents → deliverables → commandbox → logs → storage |

### Pannelli

#### 1. Tasks (Priorità #1)
Lista task con filtri:
- **Active**: task non completati
- **Completed**: task completati (barra sopra)
- **All**: tutti i task

Click su un task per togglare stato (done/undone).

#### 2. Agents (Priorità #2)
Grid 2x4 card agenti:
- **Icona + Nome** — identificatore visivo
- **Status dot** — online (verde) / working (blu) / offline (grigio)
- **Fase attiva** — es. "Fase 4"

Click su card per log entry informativo.

#### 3. Deliverables (Priorità #3)
Lista file con:
- Icona per tipo (HTML, Markdown, TXT)
- Badge "NEW" per file nuovi
- Meta: dimensione + data

**Click apre modal** con preview primi 50 caratteri.

#### 4. Command Box (Priorità #4)
Input comandi + suggestion chips:
```
/fase 4 dashboard
/fase 5 docs
/fase 6 qa
/fase 7 outreach
/fase 8 social
/status
```

Tasto **Enter** o bottone **Execute** per inviare.

#### 5. Live Logs (Priorità #5)
Scroll auto-bottom, max 100 entry. Livelli:
- `[INFO]` — blu
- `[SUCCESS]` — verde
- `[WARNING]` — arancione
- `[ERROR]` — rosso

#### 6. Storage (Priorità #6)
Barra progresso per ogni volume:
- **Verde** — <80% usato ( >20% libero )
- **Arancione** — ≥80% usato ( <20% libero ) ⚠️
- **Rosso** — ≥95% usato (critico)

**Textarea notes** — auto-save su LocalStorage ogni 500ms.

---

## Comandi Disponibili

### `/fase <numero> <progetto>`
Attiva la fase specificata per il progetto.

**Esempi:**
```bash
/fase 4 agent-dashboard
/fase 5 mindscript-docs
/fase 6 security-audit
```

Effetti:
- Log entry: "Switched to Fase X for [project]"
- Aggiorna visualmente gli agenti in quella fase a "working"

### `/status`
Mostra agenti attualmente in stato "working".

Output log:
```
Active agents: Senior-Dev, Tech-Writer
```

### `/help`
Elenco comandi disponibili.

---

## LocalStorage

Chiavi utilizzate:
```javascript
'dashboard_notes'    // Contenuto textarea notes
```

**Nota:** I dati mock (agenti, task, deliverables) non persistono — al refresh tornano ai valori default.

---

## Personalizzazione

### Colori
Modifica le CSS custom properties in `<style>`:
```css
:root {
  --accent-success: #10B981;   /* Verde */
  --accent-warning: #F59E0B;   /* Arancione */
  --accent-critical: #EF4444;  /* Rosso */
  --accent-info: #3B82F6;     /* Blu */
}
```

### Mock Data
Modifica array JavaScript in fondo al file:
- `agents[]` — aggiungi/modifica agenti
- `tasks[]` — aggiungi/modifica task
- `deliverables[]` — aggiungi file
- `logs[]` — log iniziali
- `storage[]` — volumi storage
- `generatePreview()` — contenuti preview modal

---

## Troubleshooting

| Problema | Soluzione |
|----------|-----------|
| Layout rotto | Ricarica pagina (Ctrl+R / Cmd+R) |
| LocalStorage pieno | `localStorage.clear()` in console |
| Modal non si apre | Verifica che `generatePreview()` non lanci errori |
| Logs non scrollano | Click nel pannello logs per focus |

---

## API Interne (per estensioni)

Funzioni JavaScript globali disponibili:

```javascript
// Aggiungi log entry
addLog('Messaggio', 'info');        // livelli: info, success, warning, error

// Aggiorna rendering
renderAgents();
renderTasks();
renderDeliverables();
renderLogs();
renderStorage();

// Modal
showModal(deliverableObject);
hideModal();

// Utilities
updateClock();
loadNotes();
```

---

## Changelog

### v1.0.0 (2026-03-07)
- Release iniziale
- Dashboard completo con 8 agenti
- Comandi /fase, /status, /help
- Modal preview deliverables
- LocalStorage notes
- Responsive layout

---

*MindScript — Agent Command Center v1.0*
