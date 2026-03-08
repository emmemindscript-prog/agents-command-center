# Dashboard Style Guide — Agent Command Center
**Per:** Mocha AI / Reimplementation  
**File reference:** `dashboard.html`  
**Version:** 1.0

---

## 🎨 Color System

### Backgrounds
| Token | Hex | Usage |
|-------|-----|-------|
| `--bg-primary` | `#0F0F0F` | Body background |
| `--bg-card` | `#1A1A1A` | Cards, containers |
| `--bg-hover` | `#252525` | Hover states |
| `--bg-input` | `#262626` | Input fields |

### Accents (Semantic)
| Token | Hex | Usage |
|-------|-----|-------|
| `--accent-success` | `#22C55E` | Online, completed, OK |
| `--accent-warning` | `#F97316` | Warning, queued, attention |
| `--accent-critical` | `#EF4444` | Error, offline, critical |
| `--accent-info` | `#3B82F6` | Info, working, neutral |
| `--accent-purple` | `#A855F7` | Agent special actions |

### Text
| Token | Hex | Usage |
|-------|-----|-------|
| `--text-primary` | `#F5F5F5` | Headings, primary text |
| `--text-secondary` | `#A3A3A3` | Descriptions, meta |
| `--text-muted` | `#6B7280` | Timestamps, hints |

### Borders
| Token | Hex | Usage |
|-------|-----|-------|
| `--border` | `#2A2A2A` | Standard borders |
| `--border-active` | `#3A3A3A` | Hover/active borders |

---

## 📐 Spacing

```css
--space-xs: 4px;
--space-sm: 8px;
--space-md: 16px;
--space-lg: 24px;
--space-xl: 32px;
--space-2xl: 48px;
```

---

## 🔤 Typography

```css
font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif;

/* Scale */
--text-xs: 12px;
--text-sm: 14px;
--text-base: 16px;
--text-lg: 18px;
--text-xl: 20px;
--text-2xl: 24px;
--text-3xl: 32px;

/* Weights */
--font-normal: 400;
--font-medium: 500;
--font-semibold: 600;
--font-bold: 700;
```

---

## 📦 Components

### Card
```css
.card {
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: var(--space-lg);
}
```

### Status Dot
```css
.status-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  display: inline-block;
}
/* Classes: .online, .working, .offline, .warning, .error */
```

### Button Primary
```css
.btn-primary {
  background: var(--accent-info);
  color: white;
  border-radius: 8px;
  padding: 10px 20px;
  border: none;
  font-weight: 500;
  cursor: pointer;
}
```

### Button Secondary
```css
.btn-secondary {
  background: var(--bg-hover);
  border: 1px solid var(--border);
  color: var(--text-primary);
}
```

### Input
```css
.input {
  background: var(--bg-input);
  border: 1px solid var(--border);
  border-radius: 6px;
  padding: 12px 16px;
  color: var(--text-primary);
}
```

### Tab
```css
.tab {
  padding: 8px 16px;
  border-radius: 6px;
  cursor: pointer;
}
.tab.active {
  background: var(--bg-hover);
  color: var(--text-primary);
}
```

---

## 📱 Responsive Breakpoints

| Breakpoint | Width | Layout |
|------------|-------|--------|
| Mobile | < 768px | 1 column |
| Tablet | 768px - 1024px | 2 columns |
| Desktop | > 1024px | 3 columns (top), 2 (bottom) |

---

## 🎯 Icons (SVG inline)

Use inline SVG, no external dependencies:

```html
<!-- Clock -->
<svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
  <circle cx="12" cy="12" r="10"/>
  <path d="M12 6v6l4 2"/>
</svg>

<!-- File -->
<svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
  <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/>
  <polyline points="14 2 14 8 20 8"/>
</svg>

<!-- Check -->
<svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
  <polyline points="20 6 9 17 4 12"/>
</svg>
```

---

## 🧩 Grid Areas

```css
.dashboard-grid {
  display: grid;
  gap: 24px;
  grid-template-areas:
    "header header header"
    "tasks agents deliverables"
    "commandbox commandbox logs"
    "storage storage storage";
}

@media (max-width: 1024px) {
  .dashboard-grid {
    grid-template-areas:
      "header header"
      "tasks agents"
      "deliverables deliverables"
      "commandbox logs"
      "storage storage";
  }
}

@media (max-width: 768px) {
  .dashboard-grid {
    grid-template-areas:
      "header"
      "tasks"
      "agents"
      "deliverables"
      "commandbox"
      "logs"
      "storage";
  }
}
```

---

## ✅ Checklist Implementazione

- [ ] CSS variables all defined
- [ ] Dark theme default
- [ ] All 8 agent cards with correct icons
- [ ] Task tabs styled
- [ ] Status dots colored correctly
- [ ] Command box prominent
- [ ] Logs monospace font
- [ ] Modal for deliverables
- [ ] Responsive on all breakpoints
- [ ] No external dependencies except fonts (optional)
