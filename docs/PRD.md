# PRD: Agent Command Center Dashboard
**Versione:** 1.0  
**Data:** 7 Marzo 2026  
**Progetto:** agent-command-center

---

## 🎯 Overview
Dashboard professionale per orchestrazione e monitoraggio di 8 agenti AI in workflow a fasi (1-8). Self-hosted, responsive, pronta per porting su Mocha come app reale.

---

## 👤 User Persona
**Nome:** Egix  
**Ruolo:** Solopreneur, costruttore di sistema MindScript  
**Necessità:** Vedere tutti gli agenti, task, deliverable e stato in un unico posto. Lanciare fasi direttamente dalla dashboard. Monitoraggio VPS.

---

## 🏗️ Architecture

### Tech Stack
- **Frontend:** Vanilla HTML5 + CSS3 + JavaScript (ES6+)
- **Styling:** CSS custom properties, Flexbox/Grid
- **Icons:** Inline SVG (no dependencies)
- **State:** LocalStorage per persistenza temp
- **No build tools:** File statico apribile direttamente

### File Structure
```
agent-command-center/
├── dashboard.html              # Dashboard principale
├── docs/
│   ├── PRD.md                 # # Vale per te
│   ├── market-report-*.md     # # Vale per te
│   ├── dashboard-style-guide.md
│   └── dashboard-prompt-for-mocha.txt
├── README.md
├── MANUAL.md
├── QA-REPORT.md
└── .gitignore
```

---

## 🎨 Design System

### Color Palette (Dark Theme)
```css
--bg-primary: #0F0F0F;       /* Sfondo principale */
--bg-card: #1A1A1A;        /* Card/container */
--bg-hover: #252525;       /* Hover state */
--border: #2A2A2A;         /* Bordi sottili */
--border-active: #3A3A3A;  /* Bordi attivi */

--text-primary: #F5F5F5;    /* Testo principale */
--text-secondary: #A3A3A3;  /* Testo secondario */
--text-muted: #6B7280;      /* Testo disabilitato */

--accent-success: #22C55E;  /* Verde - success */
--accent-warning: #F97316;  /* Arancio - warning */
--accent-critical: #EF4444; /* Rosso - critical/error */
--accent-info: #3B82F6;     /* Blu - info/neutral */
--accent-purple: #A855F7;   /* Viola - agenti special */
```

### Typography
- **Font:** System font stack (Inter-like)
- **Scale:** 12px, 14px, 16px (base), 18px, 20px, 24px, 32px
- **Weights:** 400 (regular), 500 (medium), 600 (semibold), 700 (bold)

### Spacing
```css
--space-xs: 4px;
--space-sm: 8px;
--space-md: 16px;
--space-lg: 24px;
--space-xl: 32px;
--space-2xl: 48px;
```

### Border Radius
- Cards: 12px
- Buttons: 8px
- Inputs: 6px
- Status dots: 50% (circle)

---

## 📐 Layout Structure

### Grid System
```
┌─────────────────────────────────────────────────┐
│  HEADER: Logo + Project Status + Current Time   │
├─────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌──────────┐ │
│  │   TASKS     │  │   AGENTS    │  │ DELIVER  │ │
│  │  (Priority) │  │  (Status)   │  │ ABLES    │ │
│  └─────────────┘  └─────────────┘  └──────────┘ │
├─────────────────────────────────────────────────┤
│  ┌────────────────┐  ┌──────────────────────────┐│
│  │  COMMAND BOX   │  │      LOGS LIVE         ││
│  │                │  │                        ││
│  └────────────────┘  └──────────────────────────┘│
├─────────────────────────────────────────────────┤
│  ┌───────────────────────────────────────────┐  │
│  │       STORAGE / VPS STATUS                │  │
│  └───────────────────────────────────────────┘  │
└─────────────────────────────────────────────────┘
```

### Responsive Breakpoints
- **Desktop:** 3 colonne (Tasks | Agents | Deliverables), resto 2 colonne
- **Tablet:** 2 colonne
- **Mobile:** 1 colonna, card impilate verticalmente

---

## 🧩 Componenti UI

### 1. Header Bar
- Logo "Agent Command Center" (testo + icona fantasma 👻)
- Progetto attivo (badge)
- Data/ora attuale (auto-refresh)
- Status connessione (dot verde/grigio)

### 2. Tasks Section (Priority #1)
**Card principale con:**
- Tabs: Attivi | In Coda | Completati
- Lista task con:
  - Icona tipo (código, doc, search, etc.)
  - Titolo task
  - Agente assegnato (badge colorato per fase 1-8)
  - Stato progress bar o "X min fa"
  - Priorità indicator (dot)

### 3. Agents Section (Priority #2)
**Grid 8 card:**
1. Manager (Fase 1) - 💼
2. Atlas (Fase 2) - 🌍
3. Product Manager (Fase 3) - 📋
4. Senior Dev (Fase 4) - 💻
5. Tech Writer (Fase 5) - 📝
6. Sentinel (Fase 6) - 🛡️
7. Copywriter (Fase 7) - ✍️
8. Clip/Postiz (Fase 8) - 📱

**Per ogni card:**
- Nome agente + icona
- Stato: Online / Working / Offline (colored dot)
- Task corrente (if any)
- Ultima attività
- Azione rapida (button icon)

### 4. Deliverables Section (Priority #3)
**Lista scorrevole:**
- File icona per tipo (.md, .html, .json, .js)
- Nome file + preview prime 50 char
- Timestamp
- **Click → apre modale preview** (syntax highlight)
- Badge: New | Viewed | Modified

### 5. Command Box (Priority #4)
**Input prominente:**
- Placeholder: "Esegui comando o seleziona azione..."
- Dropdown suggerimenti: fasi 1-8, status, clear logs
- Button "Esegui" (primary)
- History comandi recenti (sotto)

**Comandi supportati:**
- `/fase 1 foreverpic` → lancia setup
- `/fase 4 taskflowai` → lancia coding
- `/status` → refresh all
- `/clear` → pulisci logs

### 6. Logs Live (Priority #5)
**Terminal-style ma pulito:**
- Timestamp [HH:MM:SS]
- Badge livello: INFO | SUCCESS | WARNING | ERROR
- Messaggio log
- Auto-scroll (toggle on/off)
- Clear button
- Max 100 righe (circular buffer)

### 7. Storage/VPS Section (Priority #6)
**Card con:**
- Progress bar spazio usato/totale
- Warning if < 20% libero (giallo/arancio)
- Grid cartelle:
  - /projects
  - /agents
  - /memory
  - /logs
  - /docs
- Per cartella: dimensione, ultima modifica
- **Sezione Note operative** (textarea, save to localStorage)

---

## ⚙️ Functional Requirements

### MUST HAVE
- [ ] Responsive layout (mobile-first)
- [ ] Dark theme con accenti colorati
- [ ] 8 agent cards con stati
- [ ] Task list con 3 tab
- [ ] Deliverables cliccabili con modale preview
- [ ] Command box con suggerimenti
- [ ] Logs live con auto-scroll
- [ ] Storage monitor con warning
- [ ] Simulated data (mock) per demo/pronta a Mocha

### SHOULD HAVE
- [ ] LocalStorage persistenza preferences
- [ ] Export/import configurazione
- [ ] Keyboard shortcuts (Cmd+K command palette)
- [ ] Animazioni micro-interazioni (fade, slide)

### NICE TO HAVE
- [ ] WebSocket reale per live updates
- [ ] Theme toggle (dark/light)
- [ ] Sound notifications
- [ ] Drag & drop task reorder

---

## 🎯 Per Mocha Porting

### `docs/dashboard-prompt-for-mocha.txt`
Prompt completo per ricreare questa dashboard come app funzionante su Mocha, includendo:
- Design system con codici colore esatti
- Componenti elencati sopra
- Responsive requirements
- Mock data structure

### File per Mocha
- `dashboard.html` → base per app Mocha
- `dashboard-style-guide.md` → reference design
- `dashboard-prompt-for-mocha.txt` → instruction prompt

---

## 🔗 Integration Points

### Future Connections (placeholder)
| Service | Endpoint | Purpose |
|---------|----------|---------|
| OpenClaw | `/api/status` | Agent status |
| GitHub | `/repos` | Deliverable sync |
| VPS | `/system/disk` | Storage monitor |
| Logs | `/logs/stream` | Real-time logs |

---

## 📋 Success Criteria
1. Dashboard si apre senza errori (file locale)
2. Responsive: OK su 320px (mobile) e 1920px (desktop)
3. Colori conformi a palette specificata
4. Tutti i 6 moduli principali visibili e funzionanti
5. Command box accetta input e mostra feedback
6. Deliverables aprono modale on click
7. Storage mostra warning se simulato < 20%
8. Pronta per Mocha: prompt completo fornito

---

**Autore:** Product Manager Agent  
**Review:** Awaiting Senior Dev (Fase 4)
