---
name: weltklasse-webdesign
description: "Wende die destillierten Regeln aus 150 analysierten Webdesign-Videos an: Ziel vor Pixel, Designsystem mit semantischen Tokens, 4-Punkt-Spacing, Type-Scale-Blueprint, Container Queries, performante GSAP-/Scroll-Animationen (FLIP, function-based ScrollTrigger), barrierefreie Forms, WCAG- und Core-Web-Vitals-Checks sowie ein ehrlicher KI-Agenten-Workflow mit Skills, Evals und Figma-MCP. Zu nutzen bei jeder neuen Website, Landingpage, Portfolio-Seite, Designsystem-Aufgabe und bei KI-gestütztem Design-zu-Code."
---

# Weltklasse-Webdesign

Arbeits-Skill aus 150 vollständig gelesenen Fachvideos (24 KI-Agenten ·
21 Layout · 18 Typo/Farbe · 21 Animation · 18 UX · 15 Designsysteme ·
15 Mobile/A11y/Performance · 18 Award). Die ausführliche Begründung mit
Videonummern steht in `weltklasse-webdesign/DESIGN_REGELN.md` — diese Datei
ist die ausführbare Kurzform. Bei Widerspruch gilt diese Skill für den
Workflow, DESIGN_REGELN.md fürs Warum.

## Ablauf (immer in dieser Reihenfolge)

1. **Ziel klären.** Ein Satz: Wer soll hier welche eine Handlung tun?
   Strategie-Fragen: Was wird verkauft/angeboten? Wem hilft es? Welches
   Ziel hat die Seite (die HERO-Aktion)? Ergebnis: Value Proposition
   (ein Satz) + Primär-CTA. Kein Design vor dieser Klärung.
2. **Art Direction.** Mega-Moodboard (Referenzen sammeln, Muster benennen),
   Stil als Satz fixieren („minimal, confident, bold“). Palette aus
   Tailwind-Zinc/Neutral/Stone oder Markenfarben; Typeface mit Swiss-/
   Charakter-Anmutung (Fontshare/Google Fonts/Variable Fonts).
3. **Papier-Wireframe.** Blöcke und Inhalt, kein Layout-Fetisch. Dem Kunden
   abnehmen. Dann erst Desktop+Mobile hochauflösend.
4. **Designsystem-Fundament** (vor allem Generieren): Primitives
   (Farben/Spacing-Skala) → Semantic (Rollen) → Mapped (Verwendung).
   Primitives nicht publizieren. Components als Variant-Sets.
5. **Bauen in Etappen.** Klein anfangen (Hero statt Landingpage), Fundament
   vor Agent. KI-Push nach Figma erst, wenn man zufrieden ist.
6. **Testen.** Keyboard-only (Maus weg), Formular-Fehlerfall, LCP/CLS/
   INP messen, Mobile-Realgerät oder min. DevTools-Responsive-Modus.

## Harte Regeln

### Layout & Spacing
- 4-Punkt-System: jeder Abstand durch 4 teilbar. Innenabstand < Außenabstand
  des Containers (Gruppierung). Margin ans größere Element ableiten.
- Nähe = Beziehung: gleiche Informationseinheit eng, fremde Gruppen weit;
  neue Section = deutlich größerer Sprung (exponentielle Skala).
- Vordefinierte Breakpoints (475/640/768/1024/1280/1536, mobile-first)
  statt Flick-Breakpoints; Container-Utility mit max-width = Breakpoint.
- Container Queries für Komponenten: `container-type: inline-size`;
  Schwellen aus dem Grid rechnen (`calc(30ch * 4 + 3rem)`).
- Grid-Muster: `margin:auto` isoliert Flex-Items; `grid-template-areas`
  als Blaupause; Stacking per `grid-area: 1/1`; even columns per `flex: 1`;
  responsive wrapping per `repeat(auto-fit, minmax(300px, 1fr))`;
  Sticky Footer per `grid-template-rows: auto 1fr auto`;
  Card-Buttons per `margin-top: auto` ausrichten.

### Typografie & Farbe
- Labels ≠ Paragraphen (Labels: 1–2 Wörter, kleine Line-Height;
  Paragraphen: mehrzeilig, größere LH). Basis 16px, Inkremente in 2px
  (Labels 10/12/14/16, Paragraphen 12/14/16/18) oder Type-Scale mit
  begründeter Varianz. Niemals Generator-Zahlen ohne System übernehmen.
- Leading: längerer Text → lockerer (16px/24px ≈ 1,5× als Start); kurze
  Texte enger. Tracking: größer/fetter → enger; kleine Größen leicht
  positiv. Rags glätten, Widows/Orphans vermeiden, nie Type stretchen,
  echte Zeichen (×, „ “).
- Max. 1–2 Fonts (Heading/Brand + Body). Keine dritte Schrift „weil hübsch“.
- Farbe: Value = Kontrast (in S/W prüfen). ≤2–3 Hue-Familien. Background
  zuerst. WCAG AA ≥ 4,5:1 — mit Tool prüfen (ColorSafe o. ä.), nicht raten.
  Paletten aus 15–20 Moodboard-Pins sampeln, mit Blend/Tint vereinen.

### Hero & Conversion
- H1 = Value Proposition (kurz, ~6 Wörter); Subtext ohne Wiederholung;
  kontraststarker CTA mit Social Proof direkt daneben; Ghost-Button nur
  für Sekundär-Aktion. Above-fold Sneak-Peek + Scroll-Cue.
- Reihenfolge: Nav (Logo links, 3–4 Links + CTA rechts) → Hero →
  3-Bullet-Sektion → Social Proof → CTA-Wiederholung mid-page → FAQ →
  Footer als Navigation.
- CTA erst NACH der Story (eine fokussierte Aktion). Benefits in Zahlen
  („spart ~3 Stunden“). Kein Click-Count-Optimieren auf Kosten der
  Completion.
- Portfolio: Arbeit in 30 s sichtbar, kein Verstecken hinter
  Click-to-unlock/Slidern; Open-Graph-Image setzen; Gesicht zeigen.

### Animation
- Nur Transform + Opacity animieren. Keine Schatten-/Filter-Flut.
- Layout-Wechsel = FLIP (getState → ändern → from → play).
- Horizontaler Scroll: containerAnimation ist Pflicht für Section-
  Trigger; Scroll-Distanz = Track − Fenster; function-based values +
  `invalidateOnRefresh: true` für Responsive.
- Page Transitions: Exit UND Entry (nie onClick-Hack); Display-State
  verzögert nur die Anzeige, nicht das Routing.
- Hover-Effekte: robuste Timeline mit Labels statt Einzel-Tweens;
  Magnetic Buttons per quickTo mit Zentrum-Mathematik (rect + W/2,H/2),
  Faktor ~0,5.
- Scroll-Scrubbed Lottie: autoplay false, Frame = Distanz ÷ px-per-frame.
- Award-Sequenzen aus 3–4 einfachen Layer-Animationen montieren,
  erst Breakdown zeichnen (Dry-Run), dann coden.

### UX, Forms, Research
- IA-Dreiklang User × Content × Context; Content-Audit vor Umbau;
  kognitive Last per Filter/Suche/Sortierung senken; Einstiegspunkte ≠ nur
  Homepage. Mental Models respektieren (Erwartung an der erwarteten Stelle
  erfüllen).
- Forms: eine Spalte, persistente Labels ÜBER dem Feld (nie Placeholder
  als Label), Feld als sichtbare Fläche, Fokus-Zustand klar, Fehler inline
  unter dem Feld nach Blur (nie auf Fokus schreien), Feldlänge =
  erwartete Eingabelänge, verwandte Felder gruppieren/Multi-Step,
  Selects leer lassen (Smart Default nur bei ~90 %-Mehrheit),
  primärer Button rechts, kein Reset, „(optional)“ markieren statt
  Required-Sternchen, CTA mit Ergebniswort („Find Flights“).
- Pretests: qualitative Interviews (Brief: Goal/Questions/Method;
  neutrale, offene Fragen; „Warum?“ wiederholen) und Usability-Tests
  (qualitativ × moderiert × remote sinnvoll mischen). False Consensus
  aktiv bekämpfen — eigene Intuition ist kein Beweis.
- Keine Dark Patterns: kein Confirmshaming, keine versteckten Gebühren,
  keine Trick-Fragen, kein Privacy Zuckering.

### Designsysteme & Tokens
- Tokens in Schichten: Primitives (pure Werte, `color/hue/step`, 100er-
  Skala mit 50er-Zwischenschritten) → Semantic (Rolle: success/error/
  neutral…) → Mapped (text/icon/border/surface …). Nur verwendete
  Skalenfarben mappen. Multi-Brand im Alias-Level, Dark-Mode im
  Mapped-Level (Start: Light invertieren, dann A11y nachjustieren),
  Responsive-Größen in eigener Collection.
- Konsistente Status-Slugs (icon/text/border/surface {status});
  `action` = Farbe des Elements, `on-action` = Inhalt darauf;
  `surface page` ist Pflicht-Token (gegen Eyeballing).
- Eine Zahlenskala (0/25/50/100/200…900) speist Spacing, Radius,
  Border-Widths — keine Zufallszahlen außerhalb.
- Variants als Component Sets (Property=Wert-Kombinationen eindeutig,
  booleans werden Toggles); Slash-Konvention für Altbestände
  (Merge as variants). Doku-Template: Status, Ressourcen-Links,
  Prime Component, Designer-/Engineer-Notes, häufige Varianten,
  Anatomy mit Leader-Lines, Sub-Components nach Slash-Tiefe,
  Edge Cases, Examples.

### Mobile, Accessibility, Performance
- Mobile first = destillieren: eine Kernaktion, Daumen-Zonen (unten gut,
  oben schlecht), Buttons groß und unten, Single Column ab ~450 px,
  Grid mobil ≤6 Spalten, Schrift ohne Thin/Light auf kleinen Screens.
- CSS-Tricks: `min()` für Padding, `clamp(min, calc(7vw + 1rem), max)`
  für fluide Headings (zoomt mit), `100dvh` statt `100vh`, aspect-ratio +
  object-fit cover für konsistente Bilder, `inert` für sauber versteckte
  Menüs (nicht nur opacity).
- LCP: Request-Kette lesen (HTML→JS→JSON→Bild = Discoverability),
  AVIF/WebP komprimiert auf Anzeigegröße (1 MB → 15–32 KB), preload +
  fetchpriority=high nur getestet, lazy erst ab Bild 2.
- CLS: Dimensionen/aspect-ratio überall, Banner im Server-HTML inlinen,
  Font-Fallback metrisch angleichen, Critical CSS ins HTML.
- INP: schwere Arbeit in Web Worker auslagern; im Lab unsichtbar →
  RUM/Timespan validieren.
- Bilder: responsive Varianten (srcset/CDN), Dateigröße ≠ Anzeigegröße,
  Metadaten strippen, SVG für Logos, nie Wichtige lazy laden.
- A11y-Basics: `<title>` einzigartig, `lang`, Alt-Texte, alles per
  Tastatur, Transkripte für Audio (SEO-Bonus), Linkzweck erkennbar,
  valides Markup. ARIA sparsam: aria-expanded/controls beim Toggle,
  Escape gibt Fokus an Trigger zurück, Pfeile mit Wrap-around,
  tabindex 0 vs. −1 bewusst. Skip-Links und sichtbare, kontrastreiche
  Fokuszustände sind Pflicht — No-Mouse-Test vor Launch.

### KI-Agenten-Workflow
- Skills: Description explizit („Use when …“), Beispiele getrennt von
  SKILL.md (2–3+ verschiedene), `examples/`-Ordner für Screenshots.
  Evals als Pass/Fail mit separatem Grading-Agent; memory.md kurz;
  Skill-Editor regelmäßig laufen lassen.
- Fundament vor Generierung (shadcn create/Presets/Blocks zuerst,
  dann MCP/Agent). Live-Daten des gewählten Systems sind Kontext —
  generische Ergebnisse ohne Beispiele sind vorhersagbar mittelmäßig.
- Figma-MCP: `/figma-generate-library`, `/figma-spec`,
  `/figma-use-motion`, `/figma-design-to-code`,
  `/figma-implement-motion`. Figma-Skills sind inkonsistent; Audit- und
  A11y-Skills sind der verlässlichste Nutzen. Immer gegen Screenshot
  validieren und selbst nachbauen können.
- Deployment ehrlich prüfen: Localhost ist nicht live (DNS → Hosting →
  SSL → Dateien).
- Mensch entscheidet die letzten 10–20 %: Lesen, Geschmack, Urteil.
  Output nie ungeprüft übernehmen.

## Ausgabe-Checkliste (vor „fertig“)

- [ ] Zielsatz + Value Prop + Primär-CTA stehen; Hero in 10 s verständlich
- [ ] Spacing/Typo aus System (keine Zufallszahlen), Labels≠Paragraphen
- [ ] Tokens semantisch benannt, Primitives versteckt, Modes geprüft
- [ ] Animation nur Transform/Opacity; responsive ScrollTrigger
- [ ] Formular: Labels persistent, Fehler inline auf Blur, kein Reset
- [ ] Tastatur-Test (Maus weg) inkl. Fehlerfall + Fokus-Sichtbarkeit
- [ ] LCP/CLS/Interaktion gemessen und an Ursachenschrauben gedreht
- [ ] Bilder responsive + modern komprimiert; OG-Image gesetzt
- [ ] Keine Dark Patterns; CTA sagt das Ergebnis
- [ ] Mobile destilliert (eine Kernaktion), Daumen-Zonen beachtet
