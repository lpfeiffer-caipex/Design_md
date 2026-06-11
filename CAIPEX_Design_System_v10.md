# CAIPEX — Design System
**Version 10.0 · 10. Juni 2026**
Visuelle Designsprache — keine Layout- oder Inhaltsvorgaben

---

## Was dieses Dokument ist — und was nicht

Dieses Design System definiert ausschließlich **wie Dinge aussehen** — Farben, Typografie, visuelle Zustände, Interaktionsverhalten, Animationsprinzipien, Komponentensprache.

Es definiert **nicht**: wo etwas steht, wie groß etwas ist, welche Abstände verwendet werden, welcher Inhalt wo erscheint, wie viele Spalten ein Grid hat. All das entscheidet die App selbst beim Aufbau.

**Änderungen gegenüber v9:** Form-Semantik abgeschafft (eine Form pro Elementtyp statt drei), Cherry → Carmine `#960018`, alle Buttons/Pills/Toasts magnetisch, Aufblink-Punkt gestrichen, Schriftgrößen-Minimum 10px, Hover ≠ Focus bei Inputs, Pflichtfeld-Scan statt statischem Fehlertext, Easing vereinheitlicht, §10-Tabelle korrigiert, Status-Pills ohne Beschriftung.

---

## 1. Philosophie

CAIPEX ist eine Inspektions- und Bewertungsplattform für Immobilien. Das Design spricht die Sprache von Gutachtern, Ingenieuren, Investoren und Asset Managern — präzise, klar, ohne Ablenkung.

**Kern-Prinzipien:**
- Farbe trägt Bedeutung. Nie Dekoration.
- Hierarchie entsteht durch Typografie — nicht durch Farbe oder Dekoration.
- Elemente erscheinen erst wenn sie gebraucht werden.
- Das Interface verhält sich wie ein Präzisionsinstrument.
- Kurze Wege: Folgeaktionen erscheinen immer in unmittelbarer Nähe der auslösenden Aktion.
- Kein Whitespace ohne Informationswert.

**Semantische Grundregel — absolut:**

| Bedeutung | Farbe |
|---|---|
| Positiv · Bestätigen · OK · Gut | Teal `#2f4f4f` |
| Neutral · Abbrechen · Unauffällig | Cream `#f0ece4` |
| Negativ · Kritisch · Löschen · Fehler | Cherry `#960018` |
| Text · Zahlen · Beschriftungen | Ink `#1a1916` |

**Form-Grundsatz — absolut (ersetzt die Form-Semantik aus v9):**

Die primäre Form des Systems ist **eckig**. Strukturelle Elemente — Kacheln, Panels, Confirm-Dialog, Dock, Tabellen, Farbflächen — haben keine oder minimale Rundung.

**Pill-Form (`border-radius: 999px`) ist reserviert für genau drei Elementtypen:**

| Element | Form |
|---|---|
| Buttons (alle Semantikfarben) | Pill |
| Status-Pills (20×8px, ohne Text) | Pill |
| Intent Pill (Toast) | Pill |

Bedeutung wird **ausschließlich über Farbe** unterschieden — nie über die Form. Es gibt keine Sharp/Soft-Rect/Pill-Varianten je Semantik mehr.

---

## 2. Farben

```css
:root {
  --color-base:   #ffffff;   /* Haupthintergrund — reines Weiß */
  --color-ink:    #1a1916;   /* NUR Textfarbe — kein Füllen von Flächen */
  --color-teal:   #2f4f4f;
  --color-cherry: #960018;   /* v10: Carmine — vorher #610c13 */
  --color-cream:  #f0ece4;
}
```

> **`#fafafa` (Surface) bleibt entfernt.** Kacheln und Panels werden durch Border + farbigen Schatten vom Hintergrund abgehoben — nicht durch einen Grauton.

**Ink-Regel — absolut**
`#1a1916` wird ausschließlich als Textfarbe eingesetzt. Ink füllt keine Flächen, Kacheln, Symbole, Hintergründe oder Buttons.

**Farbhierarchie — Ebenen**

| Ebene | Farbe | Verwendung |
|---|---|---|
| 1 — Base | `#ffffff` | Seite, App-Hintergrund |
| 2 — Cream | `#f0ece4` | Neutrale Aktionen, CTA-Hintergrund, Placeholder |
| 3 — Teal | `#2f4f4f` | Aktiv, Positiv, Navigation aktiv |
| 4 — Cherry | `#960018` | Kritisch, Destruktiv, Fehler |

**Border-Skala**

```css
:root {
  --border-05: rgba(26,25,22,0.05);   /* Datenzeilen-Trenner */
  --border-08: rgba(26,25,22,0.08);   /* Kachel-Datenzeilen */
  --border-14: rgba(26,25,22,0.14);   /* Button-Rahmen */
  --border-20: rgba(26,25,22,0.20);   /* Standard — Kacheln, Inputs, Tabellen */
}
```

**Trennlinien**
```css
--line-soft:   1px solid rgba(26,25,22,0.10);
--line-strong: 2px solid #1a1916;  /* strukturelle Haupttrennungen */
```

**Kachel-Schatten — je Zustandsstufe**
```css
/* Positiv */  box-shadow: 0 4px 16px rgba(47,79,79,0.15);
/* Neutral */  box-shadow: 0 4px 16px rgba(200,190,175,0.55);
/* Kritisch */ box-shadow: 0 4px 16px rgba(150,0,24,0.14);
```

**Opacity-Skala für sekundäre Texte**
```css
color: rgba(26,25,22,0.75);   /* Labels, Feldbezeichnungen — sparsam einsetzen */
color: rgba(26,25,22,0.60);   /* Inaktive Icons (Dock, Nav) */
/* Nie unter 0.60 für sichtbare Textelemente */
```

**Accessibility — Kontrastverhältnisse (auf Weiß)**
- `#1a1916`: 15.1:1 ✓
- `#2f4f4f`: 8.9:1 ✓
- `#960018`: 9.1:1 ✓
- `rgba(26,25,22,0.75)`: 7.2:1 ✓
- `rgba(26,25,22,0.60)`: ~5.1:1 ✓

---

## 3. Typografie

Eine Schriftfamilie: **Figtree**.

```html
<link href="https://fonts.googleapis.com/css2?family=Figtree:wght@400;600;700;900&display=swap" rel="stylesheet">
```

```css
--font-primary: 'Figtree', sans-serif;
```

Gewichte: 400 · 600 · 700 · 900. Keine anderen.

**Minimum-Regel — absolut: Keine Schriftgröße unter 10px.**

**Skala (Referenz — keine Vorschrift)**

| Stufe | Größe | Gewicht | Verwendung |
|---|---|---|---|
| Display | 24–36px | 700–900 | Summary-Zahlen, wichtige Zustandswörter |
| Heading | 16–20px | 700 | Abschnittstitel, Page Title |
| Body | 13px | 400–600 | Standardtext |
| Label | 10–11px | 700 | Uppercase-Labels, Kachel-Namen |
| Meta | 10–11px | 400 | Beschreibungszeilen |

Zahlen: immer `font-variant-numeric: tabular-nums`.
Labels: immer `text-transform: uppercase`, `letter-spacing: 0.06–0.08em`.

---

## 4. Zustandsskala

CAIPEX bewertet in drei Zustandsstufen, nicht in Punkten.

| Stufe | Farbe | Border-Bottom | Bedeutung |
|---|---|---|---|
| Gut | Teal `#2f4f4f` | `3px solid #2f4f4f` | Kein Handlungsbedarf |
| Unauffällig | Ink (Text) | `3px solid rgba(26,25,22,0.20)` | Beobachten |
| Kritisch | Cherry `#960018` | `3px solid #960018` | Sofortmaßnahme |

---

## 5. Status-Pills — eine Form, drei Farben, nie mit Text

Kleine Farb-Pills zeigen den Zustand. **Nie mit Beschriftung — weder im Pill noch daneben.**

```css
.badge { border-radius: 999px; width: 20px; height: 8px; display: inline-block; flex-shrink: 0; }
.badge-teal   { background: #2f4f4f; }
.badge-cream  { background: #f0ece4; border: 1px solid rgba(26,25,22,0.20); }
.badge-cherry { background: #960018; }
```

Badge-Pulse: Nur das Cherry-Badge auf Kritisch-Kacheln pulsiert.
```css
@keyframes badge-pulse { 0%, 100% { opacity: 1; } 50% { opacity: 0.78; } }
/* Dauer: 8s. animation-delay staffeln damit nicht synchron. */
```

---

## 6. Visuelle Sprache der Komponenten

### Summary Header
```css
.summary { display: flex; gap: 48px; border-bottom: 2px solid #1a1916; padding-bottom: 14px; }
.summary-num { font-size: 36px; font-weight: 900; color: #1a1916; font-variant-numeric: tabular-nums; }
.summary-num.critical { color: #960018; }
```

### Kacheln
```css
.kachel {
  background: #ffffff;
  border: 1px solid rgba(26,25,22,0.20);
  /* Schatten je Zustand — siehe Abschnitt 2 */
  border-bottom: 3px solid /* Zustandsfarbe */;
}
```

**Hover-Effekt — Linke Akzentlinie + Pfeil:**
```css
.kachel { position: relative; overflow: hidden; }
.kachel::before {
  content: '';
  position: absolute;
  left: -1px; bottom: 0;
  width: 3px; height: 0;
  transition: height 0.3s cubic-bezier(0.2, 0, 0, 1);
}
.kachel:hover::before { height: 100%; }
.kachel-arrow {
  font-size: 13px;
  color: rgba(26,25,22,0.18);
  transition: color 0.18s cubic-bezier(0.2,0,0,1), font-size 0.18s cubic-bezier(0.2,0,0,1);
}
.kachel-gut:hover .kachel-arrow   { color: #2f4f4f; font-size: 18px; }
.kachel-unauff:hover .kachel-arrow { color: rgba(26,25,22,0.60); font-size: 18px; }
.kachel-krit:hover .kachel-arrow  { color: #960018; font-size: 18px; }
```

### Buttons — eine Form, drei Farben
```css
.btn { font-family: 'Figtree', sans-serif; font-weight: 700; font-size: 11px; border: none; border-radius: 999px; padding: 7px 18px; cursor: pointer; transition: background 0.14s; }
.btn-teal   { background: #2f4f4f; color: #f0ece4; }
.btn-cherry { background: #960018; color: #f0ece4; }
.btn-cream  { background: #f0ece4; color: #1a1916; }
```

**Magnetisches Verhalten — gilt für alle Buttons, Status-Pills und die Intent Pill**
Elemente bewegen sich dezent in Richtung Cursor (max. 4px, ganze Pixel).
```js
if (!window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
  var MAX = 4;
  // mousemove:
  var nx = dx / Math.max(rect.width / 2, 1);
  var ny = dy / Math.max(rect.height / 2, 1);
  var mx = Math.round(nx * MAX * strength);
  var my = Math.round(ny * MAX * strength);
  el.style.transform = 'translate(' + mx + 'px,' + my + 'px)';
  // mouseleave → transform: translate(0,0), transition 0.3s
}
```
> Der 4px-Aufblink-Punkt bei `mouseenter` (v9) wurde ersatzlos gestrichen.
> Bei `prefers-reduced-motion: reduce` ist der Magnet-Effekt deaktiviert (JS-Abfrage, da kein CSS).

### Inputs
```css
.field {
  font-size: 13px; font-weight: 600; color: #1a1916;
  border: none; border-bottom: 1px solid rgba(26,25,22,0.15);
  background: transparent; caret-color: #2f4f4f;
}
.field::placeholder { color: rgba(26,25,22,0.35); font-weight: 400; }
.field:hover  { border-bottom: 1px solid #2f4f4f; }    /* nur Farbwechsel — kein Dickenwechsel, kein Layout-Shift */
.field:focus  { border-bottom: 1.5px solid #2f4f4f; outline: none; }
```

Hover und Focus sind unterscheidbar: Hover = 1px Teal, Focus = 1,5px Teal.

Placeholder zeigt immer einen Hinweistext (z. B. `z. B. Wohnanlage Nord`). Kein leeres Feld ohne Placeholder.

### Pflichtfeld-Scan — Fehlerzustand (ersetzt `.field.error` aus v9)

Bei Submit mit leeren Pflichtfeldern "prüft" das System das Formular — gleiche visuelle Sprache wie der Ladeindikator:

1. Eine Cherry-Scan-Linie läuft einmal vollständig über den Unterstrich des Feldes (~0,6s, Standard-Easing) und blendet am Ende aus. Kein hängenbleibendes Segment (`overflow: hidden` + Fade-out).
2. Erst danach wird der Unterstrich Cherry (`1.5px solid #960018`).
3. Gleichzeitig erscheint **rechtsbündig** unter dem Unterstrich klein der Hinweis `Bitte ausfüllen` (10px, Cherry, weiches Einblenden, absolut positioniert — kein Layout-Sprung).
4. Mehrere leere Felder werden gestaffelt gescannt (180ms Versatz, von oben nach unten).
5. Eingabe im Feld setzt den Zustand sofort zurück.

```css
.scanwrap { position: absolute; left: 0; right: 0; bottom: 0; height: 2px; overflow: hidden; pointer-events: none; }
.scanline { position: absolute; top: 0; left: -30%; width: 30%; height: 2px;
  background: linear-gradient(90deg, transparent, #960018, transparent); opacity: 0; }
.scanning .scanline { animation: field-scan 0.6s cubic-bezier(0.2,0,0,1) 1 forwards; }
@keyframes field-scan { 0% { left: -30%; opacity: 1; } 85% { opacity: 1; } 100% { left: 100%; opacity: 0; } }

.err .field { border-bottom: 1.5px solid #960018; }
.hint { position: absolute; right: 2px; top: 100%; margin-top: 3px; font-size: 10px; font-weight: 600; color: #960018;
  opacity: 0; transform: translateY(-2px); transition: opacity 0.25s cubic-bezier(0.2,0,0,1), transform 0.25s cubic-bezier(0.2,0,0,1); pointer-events: none; }
.err .hint { opacity: 1; transform: translateY(0); }
```

Kein statischer roter Fehlertext im Feld, keine rote Schrift der Eingabe.

### Datenzeilen in Kacheln
```css
/* Label links */  font-size: 10px; font-weight: 400; text-transform: uppercase; color: #1a1916;
/* Wert rechts */  font-size: 11px; font-weight: 700; color: /* Zustandsfarbe */;
```

### Tabellen
```css
.tbl { width: 100%; border-collapse: collapse; }
.tbl th { font-size: 11px; font-weight: 700; text-transform: uppercase; letter-spacing: 0.07em; color: #1a1916; padding: 10px 12px; border-bottom: 2px solid #1a1916; }
.tbl td { font-size: 12px; font-weight: 600; color: #1a1916; padding: 10px 12px; border-bottom: 1px solid rgba(26,25,22,0.20); }
.tbl tr:hover td { background: rgba(26,25,22,0.025); }
```
Status-Spalte: zentriert, nur Zeichen (↑ / — / ↓), `font-size: 13px`, `font-weight: 900`, Farbe je Status.

---

## 7. Icons

Library: Lucide Icons, outline only, `stroke-width: 1.5px`.

```css
/* Positiv */       stroke: #2f4f4f;
/* Negativ */       stroke: #960018;
/* Inaktiv Nav */   stroke: rgba(26,25,22,0.60);
/* Strukturell */   stroke: #1a1916;
/* Auf Teal/Cherry */ stroke: #f0ece4;
```

---

## 8. Ladeindikator

Eine einzelne Teal-Scan-Linie läuft von oben nach unten über alle Skeleton-Kacheln gleichzeitig — wie ein Dokument das eingelesen wird.

```css
.skel { background: #ffffff; border: 1px solid rgba(26,25,22,0.20); }
.skel-line { background: rgba(26,25,22,0.06); border-radius: 1px; }

.skel-scan { position: absolute; left: 0; right: 0; height: 2px; animation: skel-scan 2s cubic-bezier(0.2,0,0,1) infinite; }
.skel-scan-line { height: 1px; background: linear-gradient(90deg, transparent, rgba(47,79,79,0.5), transparent); }
.skel-scan-glow { height: 12px; top: -6px; background: linear-gradient(180deg, transparent, rgba(47,79,79,0.06), transparent); }

@keyframes skel-scan { 0% { top: -2px; } 100% { top: calc(100% + 2px); } }
```

Wrapper braucht `position: relative; overflow: hidden`.

---

## 9. Motion

**Easing — ein Easing für alles, ohne Ausnahmen**
```css
--ease-standard: cubic-bezier(0.2, 0, 0, 1.0);
```
Kein Bounce, kein Spring, kein Elastic. Auch Scan-Linie und Sweep nutzen das Standard-Easing (in v9 abweichend — in v10 vereinheitlicht).

**Grundanimationen**
```css
@keyframes ds-reveal   { from { clip-path: inset(100% 0 0 0); } to { clip-path: inset(0 0 0 0); } }
@keyframes badge-pulse { 0%, 100% { opacity: 1; } 50% { opacity: 0.78; } }
@keyframes sweep       { 0% { left: -50%; } 100% { left: 120%; } }
@keyframes skel-scan   { 0% { top: -2px; } 100% { top: calc(100% + 2px); } }
@keyframes field-scan  { 0% { left: -30%; opacity: 1; } 85% { opacity: 1; } 100% { left: 100%; opacity: 0; } }
```

**Pulse-Regel**
- Pulsiert: Cherry-Badge auf Kritisch-Kacheln
- Pulsiert: Die kritische Zahl im Summary Header
- Nie mehr als ein gleichzeitig pulsierendes Element pro Typ

**Prefers Reduced Motion**
```css
@media (prefers-reduced-motion: reduce) { * { animation: none !important; transition: none !important; } }
```
Zusätzlich per JS: Magnet-Effekt deaktivieren (siehe Abschnitt 6).

---

## 10. Toast — Intent Pill

Systemantwort nach abgeschlossener Aktion. Erscheint zentriert im Viewport, Screen dimmt, Hintergrund verschwimmt. **Form: immer Pill.**

```css
#pill-dim.on { background: rgba(26,25,22,0.55); transition: background 0.25s cubic-bezier(0.2,0,0,1); }
.pill-bg.blur { filter: blur(3px); transition: filter 0.25s cubic-bezier(0.2,0,0,1); }

#pill { opacity: 0; transform: scale(0.75); transition: transform 0.25s cubic-bezier(0.2,0,0,1), opacity 0.25s; padding: 10px 24px; font-size: 12px; font-weight: 700; border-radius: 999px; }
#pill.show { opacity: 1; transform: scale(1); }

/* Stromfluss-Sweep */
#pill.show::after { animation: sweep 1.4s cubic-bezier(0.2,0,0,1) 0.05s 1 forwards; }
```

**Timing:** Pill erscheint 80ms nach Dim. 2,2s sichtbar → Ausblenden 0,4s.

**Farb-Logik (nur Farbe — Form ist immer Pill):**

| Aktion | Farbe |
|---|---|
| Löschen bestätigt | Cherry |
| Bericht generieren / Speichern | Teal |
| Abbrechen / Info / Abschließen | Cream |

---

## 11. Bestätigungs-Dialog

**Einziger Dialog-Typ in CAIPEX** — kein separates Modal.

Kleiner kontextueller Dialog (200px), erscheint direkt neben dem auslösenden Button. Hintergrund dimmt + verschwimmt identisch zur Intent Pill. **Der Dialog-Container bleibt eckig** (strukturelles Element) — die Buttons darin sind Pills.

```css
.confirm-dialog {
  background: #ffffff;
  width: 200px;
  box-shadow: 0 8px 32px rgba(26,25,22,0.14), 0 2px 8px rgba(26,25,22,0.08);
  border-left: 3px solid /* Akzentfarbe */;
  /* Kein border-radius. */
}
.confirm-dialog { animation: confirm-in 0.16s cubic-bezier(0.2,0,0,1) forwards; }
@keyframes confirm-in { from { transform: scale(0.82); opacity: 0; } to { transform: scale(1); opacity: 1; } }
```

**Abbrechen-Button immer:**
```css
color: rgba(26,25,22,0.60); border: 1px solid rgba(26,25,22,0.15); border-radius: 999px;
```

**Auslöser — ausschließlich diese drei Aktionen:**

| Aktion | Dialog-Akzent | Confirm-Button |
|---|---|---|
| Löschen | Cherry `#960018` | `.btn-cherry` |
| Bericht generieren | Teal `#2f4f4f` | `.btn-teal` |
| Bericht abschließen | Cream `rgba(26,25,22,0.20)` | `.btn-cream` |

**Confirm-Flow — Timing:**
1. Nutzer klickt Confirm-Button
2. Dialog verschwindet sofort (0.1s)
3. 120ms Pause
4. Dim + Pill + Sound starten gleichzeitig
5. Pill erscheint 80ms nach Dim

---

## 12. Sound-System

Jede Confirm-Aktion hat einen charakteristischen Sound (Web Audio API). Sounds starten synchron mit Dim + Pill.

- **Löschen** — Swoosh + weicher Aufprall
- **Bericht generieren** — Harmonische Schichten, aufsteigend (KI startet)
- **Bericht abschließen** — Mechanischer Klick + zwei Bestätigungsnoten

Sounds: < 400ms, `gain < 0.35`, nie alarmierend.

---

## 13. Navigation — Floating Dock

Strukturelles Element — bleibt eckig (10px Container-Radius wie v9).

```css
#dock {
  background: #ffffff;
  border: 1px solid rgba(26,25,22,0.12);
  border-radius: 10px;
  padding: 5px;
  box-shadow: 0 4px 20px rgba(26,25,22,0.08), 0 1px 4px rgba(26,25,22,0.05);
}
.dock-item svg        { stroke: rgba(26,25,22,0.60); }
.dock-item .dock-label { color: rgba(26,25,22,0.60); font-size: 10px; font-weight: 700; text-transform: uppercase; }
.dock-item.active     { background: #2f4f4f; }
.dock-item.active svg { stroke: #f0ece4; }
.dock-item.active .dock-label { color: #f0ece4; }
```

---

## 14. Progressive Disclosure

- **Ebene 1** — Immer sichtbar: Kachelname, Badge, Kerndaten, Pfeil-Icon.
- **Ebene 2** — Bei Hover: Linke Akzentlinie wächst, Pfeil-Icon wird größer und erhält Zustandsfarbe.

---

## 15. Proximity-Prinzip

**Folgeaktionen** erfordern User-Input → immer neben dem auslösenden Element (Confirm-Dialog).

**Systemantworten** bestätigen eine abgeschlossene Aktion → global zentriert (Intent Pill).

---

## 16. Accessibility

- Kontrastverhältnis mind. 4.5:1 (WCAG AA)
- `:focus-visible { outline: 2px solid #2f4f4f; outline-offset: 2px; }` — Pflicht auf allen interaktiven Elementen
- Sounds: immer optional, nie einziger Feedback-Kanal
- Keine Schriftgröße unter 10px
- Magnet-Effekt respektiert `prefers-reduced-motion` (JS-Abfrage)

---

## 17. Anti-Patterns

- ✗ `#fafafa` als Surface-Farbe — wurde entfernt
- ✗ Ink (`#1a1916`) als Füllfarbe für Flächen, Icons oder Buttons
- ✗ Farbiger Kachel-Hintergrund je nach Zustand
- ✗ Form-Semantik (Sharp/Soft Rect/Pill je Bedeutung) — abgeschafft, Bedeutung trägt nur Farbe
- ✗ Pill-Form auf strukturellen Elementen (Kacheln, Dialoge, Dock, Flächen)
- ✗ Status-Pills mit Beschriftung — weder im Pill noch daneben
- ✗ Glassmorphism (`backdrop-filter: blur()`)
- ✗ Gradienten auf Flächen — Ausnahme: die Scan-Linien (Ladeindikator, Pflichtfeld-Scan)
- ✗ Numerische Scores auf 1–10-Skala — nur Zustandsstufen oder Prozentwerte
- ✗ Score-Balken jeglicher Art
- ✗ `contenteditable` für Inputs — nur native `<input>`
- ✗ Spring / Bounce / Elastic Easing — und keine abweichenden Easings (ein Easing für alles)
- ✗ Aufblink-Punkt bei Button-Hover — gestrichen in v10
- ✗ Statischer roter Fehlertext in Feldern — Pflichtfeld-Scan verwenden
- ✗ Gesamte Kachel pulsieren — nur Badge
- ✗ Confirm-Dialog in Bildschirmmitte wenn Auslöser am Rand war
- ✗ Separates Modal — Confirm-Dialog ist der einzige Dialog-Typ
- ✗ Schwarzer Nav-Block oben — Floating Dock
- ✗ Expand-Panel bei Kachel-Hover — nur Pfeil-Icon
- ✗ Monospace-Schriften
- ✗ Emoji in der UI
- ✗ Stock-Fotos mit Menschen
- ✗ Intent-Anzeigen länger als 2.2s (außer Fehlermeldungen)
- ✗ Mehr als ein pulsierendes Element gleichzeitig pro Typ
- ✗ Felder ohne Placeholder — Eingabe muss erkennbar sein
- ✗ Confirm-Dialog für reversible Aktionen — nur Löschen / Bericht generieren / Bericht abschließen
- ✗ Schriftgrößen unter 10px
- ✗ Label-Farben unter `rgba(26,25,22,0.60)`
- ✗ Opacity-Stufen 0.55 / 0.50 / 0.45 — Minimum ist 0.60

---

*CAIPEX Design System v10.0 — Lucas Pfeiffer — 10. Juni 2026*
