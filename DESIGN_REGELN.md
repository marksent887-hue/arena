# DESIGN_REGELN.md – Verdichtete Regeln aus 150 Video-Analysen

**Quelle:** 150 vollständig gelesene YouTube-Videos (Transkripte + Notizen in
`videos.csv` und `notes/BLOCK1–6_NOTES.md`). Verteilung: 24 KI-Agenten ·
21 Layout · 18 Typografie/Farbe · 21 Animation · 18 UX · 15 Designsysteme ·
15 Mobile/A11y/Performance · 18 Award-Analysen. Die Nummern in Klammern
(z. B. Nr. 96) verweisen auf die durchnummerierten Videos in `videos.csv`.

---

## 0. Meta-Prinzipien (gelesen in fast jedem Video)

1. **Ziel vor Pixel.** Vor Figma/Inspiration das Hauptziel der Seite in einem
   Satz definieren (wen will ich überzeugen, welche eine Handlung?). Nr. 97,
   Nr. 108. Design löst ein reales Bedürfnis, es ist nicht nur Dekoration.
2. **10-Sekunden-/30-Sekunden-Regel.** Besucher (und Recruiter) entscheiden in
   ~10 s (Hero) bzw. ~30 s (Portfolio), ob sie bleiben. Was in dieser Zeit
   nicht klar ist, existiert nicht. Nr. 97, Nr. 100.
3. **Art Direction / Moodboard zuerst.** Mega-Moodboard, Muster erkennen
   (saubere Typografie, Scroll-Verhalten, purposeful motion), in Figma
   organisieren, Stil als Satz fixieren („minimal, confident, bold“). Nr. 97.
4. **Papier vor Pixeln.** Wireframes skizzieren, Inhalt und Wertversprechen
   mit dem Kunden abnehmen, erst dann hochauflösend designen. Nr. 97, Nr. 108.
5. **Fundamentals vor Agent.** Egal ob Mensch oder KI-Agent handelt: Erst
   Designsystem/Fundament (Komponenten, Tokens, Radien) aufbauen, dann
   generieren. Agenten sind ohne Fundament ~30 % schlechter. Nr. 102.
6. **In Etappen arbeiten.** Kleine Elemente statt ganzer Landingpages in
   einem Prompt/Run. Iterative Rücksprünge (Claude→Figma→Claude) verbrennen
   Tokens und Zeit; erst pushen, wenn man zufrieden ist. Nr. 126.
7. **Früh und oft testen.** Usability-Tests früh im Prozess, mit echten
   Nutzern, gegen den False-Consensus-Effekt („ich finde es intuitiv“).
   Nr. 117. Keyboard-only-Test (Maus weglegen) ist der billigste A11y-Test.
   Nr. 147.
8. **Subtraktion.** Kreativität ist Weglassen: 1–2 Go-to-Ressourcen, 1–2
   Fonts, 2–3 Hue-Familien, 3–5 Textgrößen. Nr. 149, Nr. 111, Nr. 84.
9. **Verkaufen statt verstecken.** Arbeit zeigen, nicht hinter Klicks,
   Locks oder Slidern verstecken. Wer in 30 s keine Arbeit, Hierarchie,
   Identität und Geschwindigkeit liefert, fällt durch. Nr. 100.
10. **Intentional ungleich perfekt.** Perfekte Symmetrie wirkt falsch;
    optische Korrektur schlägt mathematische Symmetrie. Nr. 132.

## 1. KI-Agenten-Workflow (Nr. 76–79, 101–104, 126–129)

1. **Skill ≠ .md-Datei.** Eine Skill wird aus ihrer `description` automatisch
   getriggert (Name+Beschreibung entscheiden, nicht der Inhalt). Deshalb die
   Description explizit auditieren: „Use when …“. Nr. 101, Nr. 127.
2. Skill-Anatomie: `SKILL.md` (Gehirn) + optionale Templates, Referenz­dateien,
   Company-Context, `examples/`-Ordner. SKILL.md von persönlichen Beispielen
   getrennt halten (nur Relevantes laden, teilbar ohne PII). Nr. 101, Nr. 127.
3. **Mindestens 2–3 verschiedene Beispiele** geben, sonst Overfitting auf ein
   Beispiel. Konkrete Style-Referenzen (Screenshots) in `examples/` schlagen
   abstrakte Prompts. Nr. 126, Nr. 127.
4. **Evals bauen:** Pass/Fail-Checks (keine 1–5-Scores, die erfindet die AI)
   in `evals.md`; separater Grading-Agent mit sauberem Kontextfenster prüft,
   Editing-Agent iteriert, bis alles besteht. Mensch prüft die Evals selbst.
   Nr. 127.
5. `memory.md` (optional): kurze Tages-Lessons (2–3 Sätze), keine
   Überschneidung mit Evals – Memory verbessert die Skill, Evals die Ausgabe.
   Nr. 127.
6. Regelmäßig einen **Skill-Editor** laufen lassen (entfernt AI-Slop,
   Em-Dashes, „this is not X, this is Y“, hält Skills kurz). Nr. 127.
7. Frontend-Design-Skill (Anthropic): erzwingt Design-Denken (Purpose, Tone,
   Constraints, Differentiation) vor Code; bannt AI-Slop explizit (keine
   Purple-Gradients, keine generischen Rounded-Cards auf Weiß, kein Inter
   überall). Nr. 103.
8. Figma→Code (Implement Design): URL parsen → Figma-MCP holt Layout,
   Auto-Layout, Typo, Tokens, Screenshot, Assets → auf Projekt-Conventions
   mappen (vorhandene Components wiederverwenden) → Validierungs-Checkliste
   (Layout, Typo, Farben, States, Responsive, A11y) gegen den Screenshot.
   Voraussetzung: Figma-MCP verbunden. Nr. 103, Nr. 104.
9. Browser- vs. Terminal-Variante: Desktop-App ist designer-freundlicher;
   Terminal für Entwickler. Beides geht. Nr. 126.
10. Figma-MCP-Workflows (offiziell): `/figma-generate-library` (Tokens +
    Components + Styles, auch aus URL/Codebase), `/figma-spec` (Doku aus
    Selektion), `/figma-use-motion` (Animation per Prompt, danach in der
    Timeline editierbar), `/figma-design-to-code` (echte React-App, kein
    Screenshot-Lookalike), `/figma-implement-motion` (Motion 1:1 in Code).
    Nr. 104.
11. **Ehrlichkeit zu Figma Skills:** Ergebnisse sind inkonsistent („hit or
    miss“), gleiche Prompts liefern verschiedene Resultate, Runs dauern bis
    6× länger, Styles werden oft nicht angewendet (1:1-Match gesucht, sonst
    gar nichts). Viral-Behauptungen („5 Minuten, alles perfekt“) ernsthaft
    anzweifeln. Bester aktueller Nutzen: **Audit-Skills** (Designsystem-Drift,
    Accessibility-Audits mit critical/minor/major). Nr. 126.
12. Shadcn-Workflow: `shadcn create` Preset/Shuffle wählen → Projekt manuell
    scaffolden (präzise) → Blocks/Community-Registries (Code selbst prüfen!)
    → shadcn-MCP-Server einbinden → per Agent Dashboard etc. generieren.
    Ehrliche Decke: ~70 % — eigener Brand, Loading/Empty-States, Details
    bleiben Custom Design. Nr. 102.
13. KI-Extraktion: Aus einer URL ein `design.md`/JSON (Primärfarben, Fonts,
    Spacing) ziehen als Startpunkt für Tokens; ohne Skill-Nennung im Prompt
    greift die passende Skill aus dem Kontext. Nr. 101.
14. Deployment nicht vergessen: Localhost ist nicht live. Reihenfolge
    Cloudflare-DNS (autoritative Nameserver, A+Wildcard) → VPS/Hosting →
    cPanel → AutoSSL → Force HTTPS → Dateien deployen. Nr. 78.
15. Menschliche Endkontrolle bleibt: Skills liefern 80–90 %; die letzten
    10–20 % (Lesen, Geschmack, Urteil) entscheidet der Mensch. Nr. 127, Nr. 104.

## 2. Layout, Raster, Weißraum, Hierarchie (Nr. 80–82, 105–108, 130–132)

1. **Weißraum ist kein Füllmaterial.** Sechs Stufen: (1) Atmen lassen, nicht
   panisch füllen – Texturen/Farbflächen zählen als Weißraum; (2) Gruppieren
   via Nähe (Squint-Test: Mikro- vs. Makro-Ebene); (3) Hierarchie allein über
   Abstände; (4) räumliche Skala (z. B. 4/8/16/32, Mikro+Makro);
   (5) Emotion/Markenstimme (Apple premium vs. Punk chaotisch);
   (6) bewusste Unbalance braucht Anker/Gegenpunkt + Rhythmus (eng = schnell,
   weit = langsame Pause). Nr. 80.
2. **4-Punkt-System:** Jeder Abstand durch 4 teilbar (4, 8, 12, 16, 20, 24…).
   Skalierbar, für Developer verständlich. Nr. 107. (8pt ist die gröbere
   Variante desselben Prinzips.)
3. **Verschachtelungsregel:** Innenabstand < Außenabstand des Containers,
   sonst wirkt die Gruppe nicht zusammengehörig. Von außen nach innen in
   Vierern absteigen (32 → 24 → 20 …). Nr. 107.
4. **Beziehung vor Zahlen:** Abstand folgt Beziehungsstärke – gleiche
   Informationseinheit eng, fremde Gruppen weit. Semantische Nähe schlägt
   geometrische Nähe (Wetter-Icon gehört zum Heading, nicht zur Stadt).
   Nr. 132.
5. **Optische Korrektur:** Text sitzt optisch höher, wenn Padding oben =
   links; um die Differenz Bounding-Box vs. gerenderte Glyphen-Höhe nach
   oben versetzen. Nr. 132.
6. **Margin ans größere Element** ableiten; mittlere Elemente (Subtitle)
   gehören zur näheren Gruppe. Abstände in Paaren vergeben (XS, dann
   geskippt Medium, dann Large … = exponentiell). Nr. 132.
7. **Visual Hierarchy:** Elemente gruppieren, Muster bauen (Gestalt),
   scannbar machen. Beispiel Amazon-Produktseite (Galerie-Cluster, wichtige
   Infos zuerst) vs. 90er-Site (alles gleich laut). Apple: Hintergrundfarben
   gruppieren. Nr. 116.
8. **Homepage-Sequenz:** Nav (Logo links, max. 3–4 Links + CTA rechts, mehr
   in den Footer) → Hero (H1 Value Proposition, Subtext ohne Wiederholung,
   kontraststarker CTA + direkt daneben Social Proof, kleines
   Keyword-Header, eigenes Bild/Video statt Stock) → Above-Fold-Sneak-Peek +
   Scroll-Cues → 3-Bullet-Sektion → Inhalt aufbrechen → Social Proof (Logos,
   Sterne, Zahlen) → Haupt-CTA mid-page wiederholen → FAQ-Dropdowns →
   Footer = gruppierte Navigation, keine Conversion. Nr. 82.
9. **Hero-Prozess:** Strategie-Session (was/wem/warum/welches Ziel) →
   Wireframe nur mit Inhalt (Layout egal) → 3 Kreativkonzepte grob
   skizzieren → Imagery entwickeln (Komposition im Blick aufs Text-Lesbarkeits-
   Problem) → Design (Brand-Font/Hierarchie, Ghost-Button für Sekundär-CTA)
   → Conversion-Optimierung (Free, Social Proof mit Gesichtern, Featured-in-
   Logos). Nr. 108.
10. **Breakpoints vordefinieren statt bei Brüchen flicken:** 6 feste
    Breakpoints (475/640/768/1024/1280/1536, mobile-first min-width) und
    Components daran responsiv bauen — statt 16+ ad-hoc Breakpoints.
    Container-Utility-Class: width 100%, margin-left/right auto (kein
    Shorthand!), padding .5rem L/R, dann pro Breakpoint max-width =
    min-width des Breakpoints → Container schrumpft nur bei Kontakt,
    Sections bleiben aligniert. Nr. 106.
11. **Container Queries:** `container-type: inline-size` (99 % der Fälle;
    `size` hat Seiteneffekte). Komponenten reagieren auf Parent-Breite.
    Einheiten sind Hebel: em/rem/ch im Container hängen an der Container-
    Font-Size (anders als Media Queries, die auf Browser-Font-Size schauen).
    Schwellen exakt aus dem Grid rechnen: `calc(30ch * 2 + 1rem)`. Nr. 105.
12. Grid-Patterns (Werkzeugkasten): `margin: auto` isoliert Flex-Items
    (Navbar); `grid-template-areas` als sichtbare Blaupausen; `flex: 1`-Label
    als Hitbox-Vergrößerung; Stacking per `grid-area: 1/1` statt
    position:absolute; even columns per `flex: 1` bzw. `grid-auto-flow:
    column` + `grid-auto-columns: 1fr`; responsive wrapping per
    `repeat(auto-fit, minmax(300px, 1fr))` ohne Media Queries; Sticky Footer
    per `grid-template-rows: auto 1fr auto` auf body; Card-Buttons per
    `margin-top: auto` ausrichten (natürlicher als wachsende Text-Absätze).
    Nr. 130. Wix-Beleg: fr-Algorithmus = Restplatz nach Abzug aller Nicht-fr-
    Maße ÷ Anzahl fr-Tracks; Prozent-Falle (100 % + 100px = Overflow). Nr. 131.
13. CSS Grid API beherrschen: Lines/Cells/Tracks, Templates, Shorthand
    `grid-row/column/area` inkl. -1, span, Layering + z-index, implizites
    Grid/`auto-rows`, fr, minmax, repeat, gap, `grid-template-areas`
    (Layering darin schwerer — echte Sites nutzen mehrere Grids),
    justify/align-items/self/content (Default: stretch), responsive
    `repeat(auto-fit, minmax(100px, 1fr))` ohne Media Queries. Nr. 81.

## 3. Typografie (Nr. 83–85, 109–111, 133–135)

1. **Websites sind 80–90 % Text.** Inventar: H1–H6 + Paragraph + Small/Large-
   Varianten. Type-Scale-Generator (type-scale.com): Basis 14/16; Skala =
   Varianz (Minor Third = kompakt/UI, Golden Ratio = Award/Großschrift).
   Line-Height auf 8pt-Grid snappen. Nr. 83.
2. Reverse-Engineering einer Referenz: Look analysieren (z. B. Inter
   SemiBold getrackt-in bei 48px wirkt zu klein → ~72 Titel, 18 Body), dann
   Basis wählen (z. B. 18: Major Third 1.25 → 22/28/35/43/54/68; Perfect
   Fourth 75/57/43 gerundet), Dezimalen runden, Line-Height in % denken
   (Start 120, Demo 110), H6 darf = Body sein wenn bold, Body pragmatisch
   24/20/18/16/14. Figma-Text-Styles + Starter-Template. Nr. 85.
3. **Increment-Blueprint (Alternative zu Generatoren):** Basis 16px, alles
   in 2px-Schritten (±2/±4). Labels XS10/S12/M14/L16, Paragraphen XS12/S14/
   M16/L18, Headings H6 18 → 20/24/28/32/36 (LH 24→44), Mobile-Headings
   separat 20→52. Konsistenz schlägt kreative Skalen. Nr. 133.
4. **Labels ≠ Paragraphen:** Labels = wenige/ein Wort, kleine Line-Height.
   Paragraphen = mehrere Sätze/Zeilen, größere Line-Height. Ein-Wort-Texte
   sind Labels — Paragraph-Styles nur für echte Textblöcke. Nr. 133.
5. Vier Basis-Settings: Weight (Hierarchie; Font mit vielen Schnitten
   wählen), Size (Type Scale), Leading (Body 120–150 %, Headings 85–100 %),
   Tracking (Body 0 bis −1 %, Headings enger). Zusammenspiel: erst Weight,
   dann Size, dann Leading (Heading enger, Body weiter), dann Tracking.
   Nr. 110.
6. **Line-Height-Regel (Errata-bereinigt):** Längerer Paragraph → lockerere
   Line-Height (z. B. 16px Font / 24px = 1,5×; lange Texte etwas mehr,
   kurze etwas weniger). Zeilenlänge per max-width begrenzen; kurze
   Side-Notes mit 13–15 Wörtern/Zeile nur bewusst (schwerer lesbar). Nr. 134.
7. Tracking-Regeln: Größere Size → enger (−2 % bei 48px, −4 % bei 96px;
   unter 16px leicht positiv); fetterer Schnitt → enger; nach
   Design-Einsatzgröße der Typeface (Display-Fonts bei 144px oft 0,
   Helvetica bei 12–16px 0). Keine Zeichen-Überlappung. Nr. 134.
8. Ascender/Descender-Check bei enger Line-Height: dynamischer Content
   braucht Luft (72/76 statt 64), fester Content darf enger sein. Gestalt:
   zu enger Zeichenabstand gruppiert falsch. Nr. 134.
9. Rags pflegen: glatte Kurve gut, Zacken vermeiden; in Titeln per
   Wortwahl/manuellen Breaks (nur 3–5 Wörter) kontrollieren; beim
   Hierarchie-Wechsel den Rag NICHT eliminieren (Bruch trennt und schafft
   Dynamik — alternativ Content kürzen, „EST.“ statt „Established“). Nr. 134.
10. **Type Crimes:** Widows/Orphans (einsame Wörter) vermeiden, Type nie
    stretchen/schrumpfen, echte Zeichen benutzen (curly quotes statt dumb
    quotes, × statt x — copychar.cc). Lektüre: Bringhurst, *Elements of
    Typographic Style*. Nr. 134.
11. **Nur 1–2 Fonts pro Website:** eine Brand-/Heading-Font + eine lesbare
    Body/Nav-Font; das Logo zählt nicht mit (einmalig). Jede Font-Wechsel
    kostet Lese-Anpassung und verwässert die Story. Nr. 111.
12. Drei Font-Familien kennen: Serif (Eleganz/Tradition, Headings),
    Sans-Serif (clean/minimal, Default), Monospace (Code/Tech, gleiche
    Zeichenbreite). Nr. 110.
13. Zwei Kontraste: Colour Contrast (Lesbarkeit; Helligkeit der Textfarbe
    senken = sofortiger Fix; Contrast-Test Pflicht: Figma-A11Y-Plugin oder
    DevTools-Ratio) und Form Contrast (3–5 Größen pro Projekt, große
    Stufensprünge = klare Lesereihenfolge). Nr. 110.
14. Alignment: Left = Default (~90 %, konsistente Zeilenanfänge). Center
    nur für Headings (max. 2–3 Zeilen, wenige Wörter) und kurze Body-Texte
    (max. ~3 Zeilen). Right nur für kurze Texte/große Headlines. Nr. 110.
15. Weniger ist mehr bei Emphasis: ein Effekt genügt (bold ODER Farbe ODER
    Unterstrich). Farbe+Unterstrich = Link-Signal — niemals als Emphasis
    missbrauchen. Nr. 111.
16. **Variable Fonts:** Eine Datei statt 221 statischer (30–40 KB/Stück).
    Trade-off: TTF-Variablen oft 189–361 KB; auf WOFF2 konvertieren (126 KB
    ≈ 4 statische Fonts); ab ~4 Styles lohnt Variable, darunter statisch.
    Converter warnen: manche strippen die Variable-Features. Achsen finden
    per Wakamai Fondue / Axis Praxis. Standard-Achsen (wght/ital/slnt/wdth/
    opsz, lowercase) mappen auf CSS-Properties; Custom-Achsen (uppercase)
    nur via font-variation-settings. Fallen: @font-face font-weight als
    Range angeben (nicht bei 500 deckeln); font-variation-settings schlägt
    font-weight immer; Vererbung ersetzen komplett (fehlende Achse fällt
    auf Default); Lösung per CSS Custom Properties. Animierbar via
    transition auf font-variation-settings. Nr. 109.

## 4. Farbe (Nr. 84, 135)

1. **Value = Kontrast.** Hue/Saturation/Value verstehen; Value in S/W
   prüfen. Matsch entsteht durch Angst vor Saturation. Nr. 84.
2. Komplementär (Kontrast) vs. analog (Harmonie); Anzahl Hue-Familien
   begrenzen (2–3). Nr. 84.
3. Palette bauen: Pinterest-Board 15–20 Pins → Picker → Palette. Cohesion-
   Tricks: zur Basis-Farbe blenden (blend toward base), globaler Tint-Overlay
   mit niedriger Opacity, final Curves (RGB). Hintergrundfarbe zuerst. Nr. 84.
4. **A11y-Palette systematisch:** WCAG AA = ≥4,5:1 Normaltext. Workflow:
   Grayscale-Wireframe (Hierarchie ohne Farbe) → Base-Hintergrund sampeln
   (Sip) → ColorSafe (WCAG AA/AAA, Live-Ratio) → passende Vordergrundfarben
   kopieren. Alternativen: RandomA11y (getestete Kombis), ChatGPT-Prompt
   („Kombis mit Hex, WCAG 2.0 AA, kein Schwarz/Weiß“). Kein Raten + Checker-
   Loop. Nr. 135.

## 5. Animation & Interaktion (Nr. 86–88, 112–115, 124, 136–138, 150)

1. **Nur Transform + Opacity animieren** (Performance): keine Drop-Shadows,
   wenige Filter/Blur/Gradients/absolute-Positionierungen. Die
   LandoNorris.com imperiale Site bleibt buttery, weil fast alles reine
   Transforms sind. Nr. 125.
2. **GSAP FLIP:** First (getState: Size/Rotation/Position) → Last (DOM/
   Styles ändern, Reparenting erlaubt) → Invert (from() legt Offsets =
   Illusion „nichts hat sich bewegt“) → Play (Timeline, ease/duration/
   onComplete). Optionen: `scale: true` (kein Text-Reflow) vs. width/height
   (Reflow gewollt); `Flip.fit()` mappt Element auf Ziel (auch fitChild,
   auch auf früher recorded State); `absolute: true` fixt Flexbox-Breiten-
   Bugs und hält display:none-Elemente beim Fade im Flow; `nested: true`
   gegen kumulierende Kind-Offsets; `data-flip-id` für Swaps (Thumbnail →
   Vollbild); `fade: true` braucht absolute; `onEnter/onLeave` animieren
   ein-/ausgehende Elemente (Tween in der Flip-Timeline wird bei Interrupt
   zu Ende gezwungen); `props` für Farbe etc. (nativ nur Geometrie);
   stagger, spin (±N Rotationen), toggleClass, zIndex nur während Flip.
   Nr. 112.
3. **ScrollTrigger responsive pinnen:** Scroll-Distanz = Track-Breite −
   Fensterbreite; end = `+=distance`; pin + scrub (1 als Catch-up).
   Responsive nur mit **function-based values** (getScrollAmount) +
   `invalidateOnRefresh: true` — sonst veraltet die Initial-Messung beim
   Resize (Japan abgeschnitten). Nr. 136.
4. Horizontaler Scroll Standard-Rezept: Container 300vw, Sections 100vw,
   wrapper `overflow-x: hidden`, gsap.to sections xPercent:
   −100×(sections−1), ease none, pin/scrub 1, end +=3000 als Speed-Regler.
   Section-Einblendungen per `containerAnimation: scrollTween` (Pflicht!),
   Progress-Maske per width-gsap.to. Nr. 137.
5. **Lottie als Scroll-Scrubber:** Video trimmen (4–5 s) → zu Lottie-JSON
   konvertieren (Observable) oder freie Community-Datei; Alternativen
   (Video-Frame-Sync, Sprite-Sequenzen) waren ruckelig. Setup: feste
   Vollbild-Layer (negativer z-index, Content scrollt darüber), Body 500vh
   gestreckt, Gradient-Übergang, ScrollTrigger mit playhead-Tween +
   onUpdate goToAndStop(frame). `autoplay: false` ist Pflicht. Frame-
   Scrubbing: Scroll-Distanz ÷ pixelsPerFrame-Faktor (z. B. 3). Nr. 113, Nr. 138.
6. **Page Transitions richtig:** Entry ist einfach — der harte Teil ist der
   Exit. Kein onClick-Hack (kaputt für A11y/SEO, nächste Router-Nähe).
   Architektur: Transition-Wrapper mit displayChildren-State (Routing
   wechselt sofort, Anzeige verzögert) → Exit-Tween (opacity 0) → dann
   Swap + window.scrollTo(0,0) + Entry; Key-Vergleich (children.key ≠
   displayChildren.key) verhindert Initial-Fade-Out; Links mit scroll={false};
   sauberes Initial-Entry per useGSAP mit leeren Deps. Pro Seite eigene
   Entry-Animationen (Home: y+stagger, Projects: scale, About: x) aus einer
   globalen Timeline im React-Context, die jede Seite selbst befüllt und
   der Wrapper spielt + pausiert/cleart. Exit bewusst einfach halten.
   Pages-Router-Hinweis des Videos (2024); Prinzip routerunabhängig. Nr. 114.
7. **Lenis + GSAP synchronisieren:** Lenis aktuell per `lenis.on('scroll',
   ScrollTrigger.update)` + GSAP-Ticker (nichtrAF-Loop-Variante von 2023),
   `gsap.registerPlugin(ScrollTrigger)`. Video-on-scroll: Elementor-Route =
   500vh Container als Scrub-Distanz, Sticky-at-Top + Stay-in-Column, Header
   via negativem Margin darüber, z-index 0 Video / 1 Content, Quelle 30 fps
   (sonst Lag), MP4 muted ohne Controls, Padding 0. Nr. 86, Nr. 87.
8. **Award-Sequenz = 3–4 einfache Animationen kombiniert** (Layer-Denken):
   Bild wächst + Text schrumpft (clip-path + scale, position parameter `<`)
   → Strips-Reveal (3 Hintergrund-Kacheln background-size 300 %, position
   0/50/100 %, negativer Stagger) → Karten-Fahrt (xPercent −300) →
   Clip-Path-Reveal dahinter → Content settle. Erst Dry-Run/Breakdown
   zeichnen, dann coden; Werte ausprobieren (250/300/400 %) — „everyone does
   it this way“. Nr. 99.
9. **Reusable Button (Dennis-Snellenberg-Muster):** Kreis 150 % Höhe, Hover
   auf top −25 % (zentriert), Leave auf −150 % (raus oben), overflow hidden
   macht die Kurve; Breiten-Boost 150 %/125 % verstärkt. Robust nur als
   GSAP-Timeline mit Labels (Enter-Tween ab Label, Leave spielt weiter) —
   zwei unabhängige Tweens buggen bei schnellem Mauswechsel. Extra-Polish:
   0,3 s Exit-Delay per timeoutId (null-Check + clearTimeout) gegen
   Geist-Verschwinden. Nr. 124.
10. **Magnetic Button:** Wrapper klont Children (React.cloneElement + Ref),
    GSAP quickTo für x/y, MouseLeave → 0 mit elastic-ease (Wobble);
    Positions-Mathematik: clientX − (rect.left + width/2) — sonst buggy;
    Bewegung mit Faktor ~0,5 dämpfen. Nr. 124.
11. Hover-Letter-Effekt (Lando): Buchstaben in Spans, Duplikat per
    text-shadow (kein DOM-Duplikat), EX-Einheiten (2ex Versatz = x-Höhe,
    keine Pixel-Hardcodierung, funktioniert bei jeder Font-Größe/Font),
    Stagger per CSS `sibling-index()` oder nth-child/Inline-Delay.
    Intl.Segmenter statt split() (Grapheme-sicher für Emojis). Inline-Spans
    müssen für Transforms inline-block sein. aria-label auf dem Anchor,
    damit Screen Reader den Linktext lesen. Nr. 150.
12. CSS-3D-Werkzeugkasten allein mit Transform-Familie: perspective ( klein =
    dramatisch, groß = subtil), transform-origin (Default center; Ecken für
    Drehpunkte), perspective-origin (am Parent; „Kamera“ positionieren),
    transform-style flat vs. preserve-3d (Kinder im 3D-Raum), backface-
    visibility hidden für Flip-Karten, transform-box view-box/fill-box für
    SVGs. Karten-Pop-out per translate3d auf Hover. Nr. 115.
13. No-Code-Animation (Jitter): Frame fixieren, Figma-Plugin transferiert
    Elemente, noch nicht animierte Karten verstecken, Presets mit Text-
    Smoothing „none“ + Slow-Down, Animationen überlappend statt sequenziell
    starten, Loop: Ein → ~2 s bleiben → schnell raus (0,3 s/70 px). Nr. 88.

## 6. UX, Conversion, Psychologie, Forms (Nr. 89–91, 116–118, 139–141)

1. **UX = Problemlösung user-zentriert; UI = erinnerbar+bedeutungsvoll.**
   Design-Sprache = interne Standards (80 %-Regel befreit Detail-Fokus);
   Accessibility gehört zur Basis (größere Fonts, hohe Kontraste). UCD:
   Research (Personas, demografische Befragungen, Stakeholder-Interviews)
   → IA (Journey-Map ~3 m Wand, Findability = bester ROI: Tree-Tests,
   Card Sorting) → Ideation-Workshop (ganze Team, keine Idee sofort
   verwerfen, Sticker-Voting, Papier-Prototypen) → Detail-Design
   (Wireframes ohne Visuals testen) → iteratives Testen (update nach jeder
   Session). Nr. 89.
2. **Landing-Page-Formel:** (1) Value Prop in Headline, kurz (~6 Wörter,
   max 7–8; 8/10 lesen nur die Headline) (2) visueller Fokus danach (Bild/
   Video/Produkt, Qualität zählt) (3) Features UND Benefits mit Quantifizierung
   („spart ~3 Stunden“) (4) EIN fokussierter CTA NACH der Story (CTA-gestapelte
   Seiten bekommen Klicks, aber schlechte Completion — Completion schlägt
   Klicks) (5) Testimonials visuell (6) Guarantee (Free Trial ohne Karte,
   30/60-Tage-Geld-zurück) (7) Storytelling als emotionaler Rollercoaster.
   Nr. 90.
3. **Affordances führen ohne Erklärung:** Form impliziert Funktion,
   physiologisch ohne Lernen intutiert (Tür: horizontaler Balken = beidhändig
   drücken, vertikaler Griff = einhändig ziehen; Tassenhenkel = handgroßes).
   Typen: navigational (Pfad/Teppich führt), environmental (grüne Rechtecke +
   Silberkreise lesen sich nur im Kontext als Geld), systemic (Namen lehren
   statt Mathematik — Speerkämpfer > Reiter > Fußvolk). Nr. 91.
4. **Information Architecture = User × Content × Context.** Kernfrage:
   „Wo finde ich Information schnell und leicht?“ Content-Audit (Inventar,
   gruppieren, Map aller Inhalte). Cognitive Load per Filtern, Sortieren,
   Suche, Speichern/Vergleichen begrenzen (Amazon: Suche „armless office
   chair“ ~460 Treffer → Preis+Reviews → 123). Visual Hierarchy gegen
   Overload (s. §2.7). Context: Einstiegspunkte sind nicht nur die Homepage
   (Google/Social/Bookmarks); SEO entscheidet mit über Findbarkeit.
   IA ⊂ UX: UX ergänzt die emotionale, angenehme Experience. Nr. 116.
5. **Usability Testing Taxonomie:** Achsen qualitativ/quantitativ ×
   moderiert/unmoderiert × remote/in-person — erst Typ wählen, dann Methode.
   Quantitativ = Zahlen (Task-Zeit, Misclicks, Error-/Success-Rates, indirekt
   per Tool). Qualitativ = Warum (Beobachtung, Interviews, Frustrationen,
   Motivation). Kombination schlägt beides allein. Moderiert = Follow-ups
   sofort (Lab, Gorilla, Interviews). Unmoderiert = Instruktionen vorab,
   mehr Teilnehmer, natürlicheres Verhalten (First-Click, Recordings, Eye-
   Tracking, Tree-Tests). Remote = nur getrennte Orte (nicht „online“),
   spart Zeit/Geld, realistischere Nutzung. False-Consensus-Effekt als
   Begründung. Nr. 117.
6. **Qualitative Interviews selbst machen:** Research Brief (Goal,
   Questions, Method — warum vor wie) → Screening-Kriterien (Zielgruppe,
   keine Freunde/Familie wenn nicht Zielgruppe; 5 Personen decken meist
   meiste Insights ab) → Rekrutierung (Facebook/Reddit mit Erlaubnis,
   Flyer schlecht screenbar) → Guide (wenige Key-Fragen + Follow-up-Raum,
   natürlich statt Skript) → Fragen neutral & offen („Erzähle mehr über
   deine Erfahrung mit Dating-Apps“ statt „Was hasst du an Tinder?“;
   „Welche Apps nutzt du konkret?“ statt Ja/Nein) → sicherer Raum
   (kritisches Feedback willkommen, Aufnahme nur mit Erlaubnis + Zweck,
   Goal erklären) → „Warum?“ mehrfach, neutral paraphrasieren statt urteilen.
   Nr. 139.
7. **Dark Patterns erkennen & vermeiden (Ethik-Grenze):** Confirmshaming
   (Guilt-Sprache beim Kündigen, Duolingo-Eule), Misdirection (Gebühren ans
   Ende verstecken: StubHub +21 % Umsatz), Farb-Tricks (Rot-Button
   HubSpot +20 % Klicks; rote Punkte als Slot-Machine), Trick Questions
   (GameStation Seelen-Klausel 2010, 88 % lesen AGBs nicht; doppelt-negative
   Dialoge „Cancel / Continue“), Privacy Zuckering (alles kombiniert, um
   mehr Daten zu ernten als beabsichtigt). Folgen: Aufmerksamkeit als Ware,
   Data Broker (3.000 Datenpunkte pro US-Bürger), Gesundheits-Apps
   (4/5 riskant, 7/10 Suizid-Apps unter Standard). Gegenmittel: ethische
   Alternativen wählen, darkpatterns.org, EU/UK-Gesetzgebung. Nr. 118.
8. **Form-Design hartes Regelwerk:** Eine Spalte (kein Label/Input-Zickzack),
   Labels persistent ÜBER dem Feld (niemals Placeholder als Label — verschwindet
   beim Tippen, Format-Hinweise als eigenes Element außerhalb), Input als
   sichtbare Rechtecksfläche (Underline-only wird für Separator gehalten),
   Fokus-Zustand sichtbar (Border + subtile BG-Änderungen), Fehler direkt
   unter dem Feld in Rot (nicht gesammelt oben), Hilfe-Texte als Tooltip
   wenn Platz knapp, viel Whitespace (Label+Feld, zwischen Gruppen),
   Multi-Step statt Feldflut (höhere Completion), Freitextfelder nur wenn
   Daten auch genutzt werden. Nr. 140.
9. **Form-UX Vertiefung:** Top-aligned Labels (schnellste Completion, wenig
   Augenbewegung), Labels nah am Feld, keine ALL-CAPS, keine Inline-Labels
   (Anweisungen verschwinden; NN/g-Eye-Tracking), Buttons sequenziell
   (primär rechts), KEIN Reset-Button, Auswahl-Logik (~5 sichtbar zeigen,
   6–26 als Select, >26 kontextuelle Suche), Feldlänge = erwartete
   Eingabelänge (MM/YY-Format), verwandte Infos gruppieren, Prefills
   (Adress-Autocomplete, E-Mail-Domain-Vorschläge), Fortschrittsanzeige,
   HTML-Attribute (type=tel fürs Nummern-Tastatur), Input-Masken für
   Formatierung. Fehlerprävention: Inline-Validierung pro Feld auf **Blur**
   (nicht Fokus — sonst Anschreien vor dem Versuch), Select-Listen leer
   lassen (Default wird übersprungen; Ausnahme Smart Default bei ~90 %),
   Hilfe unter dem Feld, primärer Button klar abgehoben. Menschlichkeit:
   klare Sprache, Burton-Newsletter-Satz als Muster, Typing limitieren,
   A11y als Universalnutzen (Rampen-Analogie), Zeit des Users wertschätzen
   (Duke-Spendenformular: 1.000-Zeichen-Kommentarfeld ohne Datenverwendung
   gestrichen; Alumni-Frage per Research entfernt), Kontext (Unfall-Claim am
   Straßenrand / krank zum Arzttermin: Kontrast, Größe, Empathie),
   CTA benennt das Ergebnis (Delta „Find Flights“ statt „Submit“;
   „More News“ statt „More“). Optional statt Required markieren („(optional)“,
   Sternchen versteht nicht jeder; required ist Code-Attribut, kein Design).
   Kosten-Belege: Expedia-Firmenfeld ~12 Mio. $; Harris-Teeter-State-Fehler
   (VA/Virginia abgelehnt) als menschlicher Schaden. Nr. 141.

## 7. Designsysteme & Tokens (Nr. 92–94, 119–120, 142–144)

1. **Design Tokens = Designentscheidungen als Code** (JSON Key/Value;
   W3C-Format `$value`/`$type`). Zwei Schichten: Core-Tokens (color,
   spacing, fontFamily …) und Semantic- layer (z. B. primary → violet Alias).
   Toolchain: Style Dictionary (transformiert zu Web/iOS/Android);
   W3C-Keys brauchen Brücke (style-dictionary-utils); `outputReferences:
   true` erhält var()-Referenzen statt aufgelöste Werte; px→rem- und
   color/rgba-Transforms. Nr. 94.
2. **Zwei- vs. Drei-Tier-Architektur:** Zwei Tier = Primitives + Semantic
   (einfach, verbreitet: Untitled UI, Figma-Empfehlung). Drei Tier = Brand
   (pure Hexwerte/Zahlen ohne Rolle) → Alias (Rolle zuweisen: diese
   Rottöne = error, Grün = success) → Mapped (konkrete Verwendung: text/
   icon/border/surface error). Wichtig: Nicht jede Skalenfarbe wird gemappt
   (von 50 Rottönen braucht Produktion vielleicht 4). Nr. 120.
3. **Primitive Collection:** Baseline-Hues (z. B. 13 bei FDS) + Skalen
   (9-stufige Tint/Shade per Lightness-Rotation von Brand Blue oder
   Overlay-Mischungen 20/40/60/80 %); Neutrals als Ausnahme mit mehr
   Stufen (19 vorab geflattened). Naming `color/hue/step` (blue/500)
   per RenameIt in Durchgängen. Platform-Styles bündeln (118 Styles) →
   Styles-to-Variables → Collection „Primitives“ → Styles löschen.
   **Primitives beim Publizieren verstecken**, damit Designer nur
   semantische Variablen sehen. Doku per Swatch-Karten (32×32, r=4).
   Nr. 93. Figma-Variables speichern Werte für ALLE Properties
   (Radius, Animationen, Layout) und unterstützen Modes + Prototyping-
   Aktionen; gegenüber Styles: dynamische Beziehungen statt brechender
   Links. Nr. 92.
4. **Semantic/Mapped Naming (Status-Sets):** Konsistente Slugs über alle
   Statuses (icon/text/border/surface success | information | warning |
   error). Action-Semantik: `surface/border action` = Farbe des klickbaren
   Elements (meist Brand), `text/icon on action` = darauf sitzender Inhalt,
   `on-hover`-Varianten nur wo sie sich wirklich ändern. Zwei Disabled-
   Fälle: Button selbst deaktiviert vs. „on disabled“ = man ist bereits auf
   der Zielseite (minimal angepasste Farben). Surfaces: `surface page`
   (Pflicht, sonst eyeballte Hintergrundfarben), `surface primary`
   (Nav/Widgets, darf gleicher Hex sein), `surface secondary` (Karten),
   `border primary` (subtiles Grau zur Abgrenzung). Dokumentation, wann
   primary vs. secondary gilt, ist Pflicht. Nr. 120.
5. **Nummern-Skalan (Brand-Ebene):** Eine Scale (0, 25=1, 50=2, 100=4,
   200=8, 300=12, 400=16, 500=20, 600=24, 700=28, 800=32, 900=64 …) speist
   Spacing, Border-Width und Radius. Dokumentation legt fest, welcher
   Wert wo gilt — keine Zufallszahlen. Max-Werte orientieren sich am
   größten echten Spacing, nicht an Frame-Breiten. Radius-Set:
   none/small(2)/4/8/round(50); Border-Widths: 0/1/2/4. Nr. 120.
6. **Modes & Brands:** Multi-Brand im Alias-Level
   (brand1/brand2 tauschen Primitives), Light/Dark im Mapped-Level
   (Dark-Start = Light-Farben invertieren: primary/100→700, Page-Weiß→Schwarz,
   dann visuell + A11y nachjustieren). Responsive Größen in EIGENE
   Collection (Font-Size/Line-Height/Paragraph-Spacing mit Desktop/Tablet/
   Mobile-Modi) — nicht in Mapped stopfen (wird sonst zu komplex).
   Einzel-Collection-Weg: Color Variables mit Light/Dark-Modi, granular
   über Child-Components benennen (gleicher Hex ≠ gleiche Semantik:
   Weiß als Pill-Text ≠ Weiß als Background), Frame-Modus folgt Component
   oder umgekehrt. Nr. 120, Nr. 142. Semantic-Variables-Workflow (Deane):
   Primitive Black/White + 50 %-Overlays ergänzen → Semantik-Tabelle
   (Group × Role × Appearance/State × Modifier) → per Styler-Styles +
   Styles-to-Variables bulk-erzeugen (Achtung: Plugin verliert
   Primitive-Links und Leerzeichen im Namen → manuelles Relinken nötig)
   → Dark-Werte eintragen → Styles löschen außer Shadows (noch keine
   Variablen für Effekte). Nr. 143.
7. **Variants/Component Sets:** Properties mit Values; eindimensional
   (Button: standard/hover/pressed/disabled) oder mehrdimensional
   (Type × State × Size × Icon × Dark = Explosion ohne Sets). Sets
   kollabieren im Assets-Panel auf einen Eintrag (findbar), mappen eng
   auf Code. Bauen: Component → Plus im Variant-Bereich → Container =
   Component Set (gelb-gestrichelter Rahmen); Naming-Syntax
   `Property=Value` (Layername) ODER Wert in Sidebar umbenennen;
   jede Kombi muss eindeutig sein (Fehler bei Duplikaten). Property-Namen
   deskriptiv („State“ statt „Variant“); Reihenfolge nach Nutzungshäufigkeit
   sortieren. Booleans (true/false, on/off) werden automatisch zu Toggles.
   Instance-Wechsel per Dropdown oder Instance-Swap zwischen Sets.
   Publizieren (Alt+⌥+3) → nur Default-Variante sichtbar in Library.
   **Slash-Konvention im Bestand:** `Set/Type/Size/State/Icon` → alle
   selektieren → Merge as variants (84 Einzel-Buttons → 1 Set), Figma
   errät Values, Property-Namen bleiben zu vergeben. Nr. 119.
8. **Component-Doku-Template:** Name + Beschreibung + Status (z. B. Design
   fertig, iOS gebaut, Android ausstehend) → Ressourcen-Links (Cmd+K:
   Doc/Sheet/Jira) → Prime Component (die eine kopierbare Haupt-Component mit
   allen Properties, mit States/Types-Beispielen) → Notes for Designers
   (Do/Don't) → Notes for Engineers (optional) → Frequently Used Variants
   (fertig parametrierte Instanzen, bis ~10–15) → Anatomy (Screenshot,
   jeden änderbaren Parameter benennen, Leader-Lines per Autoflow-Plugin,
   bei offenem Dialog adaptieren Pfeile mit) → Sub-Components einzeln
   (Slash-Level = Tiefe: `/` Level 1, `//` Level 2 anklickbare Tags;
   Skelett-Boxen für Engineers: Auto-Layout-Werte 0, Boxen aus
   Breite/Höhe, farbcodiert) → Edge Cases (z. B. Höhe nicht erhöhen,
   Truncation-Entscheidungen) → Examples (Screenshots der Einsatz-Screens).
   Nr. 144.
9. Prominente Praxis-Warnungen: Verbleibende Styles nach Variable-Migration
   löschen; Primitives nicht publizieren; Token-Library niemals ohne echte
   Design-Beispiele ableiten; Multi-Brand braucht Widths/Radien im
   Alias-Level, nicht im Brand-Level (sonst nicht austauschbar). UI-
   Collective-Erfahrungswerte für Text (Headings+Hero kombiniert, Caption
   bei Body) sind Beispiele, keine Dogmen. Nr. 120.

## 8. Mobile, Accessibility, Performance (Nr. 73, 95–96, 121–123, 145–147)

1. **Mobile First heißt destillieren, nicht verkleinern:** Erst das
   Wichtigste (Trainline: Von/Nach Buchen), dann erweitern. Desktop-
   Screenshot in FigJam nehmen, Wichtigstes rot einkreisen (genau ein
   großer Kreis, Support nur klein) — fehlt der Kreis, leidet schon
   Desktop. Nr. 146.
2. **Daumen-Zonen & Touch:** Unten = gut erreichbar, oben = schlecht
   (Rule of Thumbs). Buttons/Links je nach Mobile-Kontext neu platzieren
   und vergrößern; Safari (URL unten) vs. Chrome (URL oben) als Prioritäts-
   Signal. Breakpoint-Realität: ab ~420–450 px Mobile-Zone (Single Column,
   weniger Imagery, primäre Funktion, Buttons umplatzieren unter ~450 px);
   Grid mobil max. 4–6 Spalten (nicht 12); Artboard Goldilocks (~360–380 px,
   iPhone 11/12) statt Extrem-Geräten; „make it til you break it“ (Brad
   Frost) statt Geräte-Listen. Nr. 146.
3. **Mobile-Typo:** Klare, lesbare Fonts, keine Display-/Cursive-
   Experimente auf kleinen Screens; niemals Thin/Light/Ultra-Thin mobil
   (Lesbarkeit killt); Font-Familie mit 7–8+ Schnitten, ausgewiesene
   Text-Gewichte (nicht pure Black/White-Extreme pauschal). Nr. 146.
4. Responsive CSS ohne Media-Query-Hölle: Padding per `min(5em, 8%)`
   (flüssig statt Breakpoint); Font-Size per `clamp(min, calc(7vw + 1rem),
   max)` — rem-Anteil macht vw zoom-bar (reines vw zoomt nicht mit);
   Images `max-width:100%` + `height:auto` (Width/Height-Attribute im HTML
   für CLS-Reserven trotzdem setzen); konsistente Bildmaße per
   aspect-ratio + object-fit cover (contain hinterlässt Lücken);
   `100dvh` statt `100vh` (mobile Browserchrome frisst sonst Scroll,
   nur am echten Gerät sichtbar; beide Deklarationen für Fallback).
   Nr. 121.
5. **Verstecken ≠ zugänglich:** Hamburger-Menüs per opacity/translate
   transitionierbar, aber Elemente bleiben tabbable und im Accessibility-
   Tree. Lösung: `inert`-Attribut beim Verstecken/Zeigen synchron setzen.
   Nr. 121.
6. **Core Web Vitals (Schwellen & Hebel):** LCP ≤2,5 s gut (>4 s schlecht,
   SEO), CLS ≤0,1 gut, Interaktion ≤200 ms als INP (Nachfolger des FID;
   Video-Stand 2023 nannte FID ≤100 ms gut / 300 ms schlecht). Messen:
   PageSpeed Insights/Lighthouse (Lab) + RUM-Feldaten (75. Perzentil) +
   Timespan-Aufnahmen für INP. Filmstrip-Video scrubben ist oft der
   schnellste Weg zu Ursachen. Nr. 96, Nr. 145.
7. **LCP-Fix-Rezept:** Wasserfall + Request-Kette (HTML→main.js→JSON→Bild)
   lesen — Discoverability ist meist das Problem, nicht das Bild. Fixes:
   async für nicht-blockierende Skripte, Bild komprimieren+resizen bis zur
   Anzeigegröße (AVIF: 1 MB → 15–32 KB), Request-Kette per preload +
   `fetchpriority=high` vorziehen (vorher testen — Preloads verschlechtern
   anderes), Fetch nicht erst in DOMContentLoaded, `loading=lazy` erst ab
   dem 2. Bild. Ideal ist HTML-Einbettung statt Client-Rendering. Nr. 96.
8. **CLS-Fix-Rezept:** `aspect-ratio` + Breiten auf allen Bildern (Wert aus
   DevTools-Tooltip), Banner/Wartezustand direkt im Server-HTML inlinen
   (JS aktualisiert nur Text; Mutationen gebündelt), Webfont-Matching
   (selbst hosten, ähnlichen Fallback wählen — Arial statt Serif zu Open
   Sans — eigene @font-face-Deskriptoren), kritisches CSS in HTML/main.css,
   nicht in spät geladene Dateien. Rest-Shifts akzeptieren statt jeden
   eliminieren. Nr. 96.
9. **INP-Fix-Rezept:** Schweren Algorithmus vom Main Thread in einen Web
   Worker auslagern (`processImage` → Worker, Code unverändert) — 2,7 s
   → 60 ms Interaktionslatenz bei gleicher ~0,5 s Arbeit im Hintergrund.
   Lab-Scores ändern sich nicht (kein User im Lab): Validierung per RUM
   (75. Perzentil, INP-Scripts-Tab) oder Lighthouse Timespan. Nr. 96.
10. **Bildauslieferung:** Moderne Formate WebP/AVIF (gleiche Qualität,
    deutlich kleiner; Demo 80 % Reduktion bei 95 % Qualität, 7 s → 400 ms);
    Squoosh zum Konvertieren; Browser-Priorität steuern (Fenster-Bild erst
    nach FCP high — per `fetchpriority=high` von Anfang an high, Demo
    LCP −22 %); niemals wichtige Bilder lazy laden; responsive Bilder per
    srcset/Größen oder CDN-Resizing (Cloudflare Images/Imgix/Cloudinary:
    5 MB → 70 KB). Audits: Lighthouse „Improve image delivery“ + „LCP
    request discovery“. Nr. 122.
11. Dateigroesse vs. Anzeigegroesse trennen: kleiner anzeigen ≠ komprimiert
    (900 KB–1 MB Hero wird trotzdem voll geladen). Für jedes Bild/Video
    eine mobile Version exportieren und per Markup/Builder umschalten;
    Metadaten strippen senkt KB ohne Dimensionsverlust; SVG-Logos;
    notfalls Brand-Color-Hex statt Bild. Nr. 146.
12. **WCAG Grundlagen (2021 + 2.2-Update Nr. 73):** Stufen A (Minimum),
    AA (Ziel für die meisten Businesses), AAA (dedizierte Software).
    Vier Prinzipien: Perceivable (Textalternativen), Operable (alles per
    Tastatur), Understandable (u. a. `lang`-Attribut), Robust (valides
    Markup). Basis-Checks: einzigartige beschreibende `<title>`s, Alt-Text
    auf jedem Bild (ohne Alt existiert es für Sehbehinderte/Suche/
    Bilder-aus nicht), alles per Tastatur (deckt auch Sprachsteuerung ab,
    die Tastatur simuliert), Transkripte für Audio (gleichzeitig SEO),
    Linkzweck aus Link/Kontext erkennbar, Tags sauber schließen (Validator).
    „Text behind visual elements“ als Merksatz (Sean Chaudhary). WordPress:
    Core WCAG 2.0 A seit 2016, Theme-Tag „accessibility-ready“, Plugins
    nicht auditiert. Prozess: Checkliste in den Workflow, Legacy scannen;
    Checker = Startpunkt, kein Endzustand. Nr. 95.
13. **ARIA-Muster (Praxiscode):** Toggle-Menü: beim Laden `aria-expanded`
    + `aria-controls` setzen; beim Toggle `aria-hidden`(!isOpen) am Menü
    synchronisieren (Screen Reader kündigt expanded/collapsed an).
    Keyboard: globaler keydown-Switch — Escape schließt UND gibt Fokus per
    .focus() an den Trigger zurück („return focus to where user came from“);
    ArrowUp/Down navigieren mit Wrap-around durch Links
    (preventDefault gegen Page-Scroll, document.activeElement als Index).
    Focus-Management: tabindex 0 = normale Tab-Reihenfolge, −1 = nur
    programmatisch fokusierbar; Fokus beim Page-Load gezielt steuern
    (Login-Username), focus/blur-Events für dynamisches aria-label.
    Drei Säulen: ARIA-Attribute, Keyboard-Navigation, Focus-Management.
    Nr. 123.
14. **Keyboard-Test (NNgroup, No-Mouse-Challenge):** Maus weg, Top-Tasks
    komplett durchlaufen (auch Formular-Fehlerfall), bei Fallen NICHT zur
    Maus greifen, sondern Gefühl notieren. Prüfpunkte: (1) klare
    Focus-States (Kontrast gegen Hintergrund; Starbucks-Grün-Beispiel),
    (2) alles erreichbar, keine Traps (Insomnia-Modal: Close nicht
    fokussierbar, kein Escape — gefangen), (3) logische Tab-Sequenz
    (visueller Fluss links→rechts, oben→unten) + Skip-Links (IKEA:
    Skip-to-Main-Content + Section-Skips). Tasten: Tab/Shift+Tab,
    Enter (Buttons/Links), Space (Checkbox/Radio), Escape (Modale/
    Dropdowns). Nr. 147.
15. Performance-Tooling komplett: Network-Wasserfall (breite Balken =
    Bottlenecks), Web Vitals Extension (Console-Logging: LCP-Element +
    Subparts Time-to-First-Byte/Render-Delay, CLS-Elemente, Interaktions-
    Messungen), Unlighthouse (alle Seiten parallel per Lighthouse,
    npx-Start, UI live, SDK für CI). Benchmarks aus dem Video: Amazon
    trotz Komplexität gut (aber CLS-Probleme), Google ~sehr gut, Reddit/
    HubSpot ~90er, astro.build ~100er. CDN (Vercel/Firebase) erledigt
    Auslieferungs-Magie. Nr. 145.

## 9. Award-Level erreichen (Nr. 97–100, 124–125, 148–150)

1. **Sequenz statt Einzeltrick:** Award-Seiten kombinieren 3–4 simple
   Animationen zu einer verschmolzenen Timeline. Breakdown-Methode: Sequenz
   in Layer zerlegen (Bild wächst/Text schrumpft → Strips-Reveal → Karten-
   fahrt → Hintergrund-Reveal → Content settle), jeden Layer einzeln bauen
   können, Dry-Run vor dem Coden. Nr. 99.
2. **Portfolio, das in 30 s überzeugt:** Clean/minimal mit wenig Text,
   Micro-Interactions, Persönlichkeit („Made in Ottawa“), Bento-Grids,
   Testimonial-Blocks. Tödlich: Template-Erkennbarkeit, Arbeit verstecken
   (Click-to-unlock, „Click to view“), Textwände ohne Hierarchie, fehlende
   Open-Graph-Images, unklare Identität, drei Fonts im Hero, Ladenzeiten.
   Kreative Spielereien (Desk-Explorer, Sounds, „press a key“) helfen nur,
   wenn die Arbeit sichtbar bleibt. Gesicht zeigen (Freelancer), OG-Image
   pflegen, Ladezeit als Teil des ersten Eindrucks designen. Nr. 100.
3. **Referenz-Werke zerlegen statt bestaunen:** Dennis-Snellenberg-
   Portfolio in 7 Components (Header, Description, Sliding Images, Contact/
   Footer, Preloader, Button, Magnetic) + 2 Shared zerlegen; Stack
   Next.js + Sass + Locomotive + Framer Motion + GSAP. Bausteine einzeln
   lernen (Curved Menu, Scroll-Galerie), dann integrieren. Nr. 124.
   Gregory-Lalle-Portfolio: sticky Index-Masken (digits getrennt animieren),
   aktive Projektliste mit Dreieck-Indikator (Step 18px), Preview-Image
   folgt Viewport-Mitte, Progress-Bar scaleY; Code per Gumroad/Pro.
   Nr. 148.
4. **LandoNorris.com als Referenz-Stack:** 7–8 Layer Three.js (Basis-Foto +
   Depth-Map für Cursor-Parallax + Alpha-Map + Roughness-Map + Shadow-
   Lage + glTF-Helm mit 7–8 Maps (Color/Metallic/Normal/Roughness: Visier
   reflektiert, Buttons nicht) + Blob-Shaders für Masken); echte 3D-Modelle
   statt Video-Scrub (Apple tut oft Video); Lenis-Scroll (vermutlich wegen
   Firefox Scroll-Driven-Animations-Lücke), trotzdem Spacebar/Find geht;
   jQuery + Tram (9 Jahre alt — Inline-Style-Updates); CSS-Masking mit
   SVG-Mask-URLs für Nicht-Rechteck-Formen, clip-path ellipse für
   Hover-Reveals; Rive (WASM in 3D-Canvas) für Rennstrecken und
   Scroll-Signatur; Curtain-Page-Transitions ohne Page-Transition-API;
   Performance durch Verzicht (keine Shadows/Filter/Blur, nur Transforms);
   Console-Easter-Egg per %c-Logging. 75.000 Zeilen Code als Anschauungs-
   material. Nr. 125.
5. **Ressourcen statt Behance/Dribbble:** Minimal Gallery,
   darkmodedesign.com, Awwwards (inkl. Blog-Case-Studies zu Prozess/Tech),
   Refero.design (etablierte Brands), StackSorted (interaktive UI-Elemente
   zum Nachbauen, wöchentlich aktualisiert). Physisch: Magazine blättern
   (Uniqlo Typo/Farben). Nutzung: Moodboard → Stil erfassen → Navigierbarkeit
   der Inspiration evaluieren → Farben/Layout/User Flow analysieren →
   in Eigenständiges verwandeln. „Creativity is subtraction“: 1–2 Go-tos.
   Nr. 149.
6. **Preise sind kein Zufallsprodukt:** Hero als 10-s-Teaser (Showreel im
   Hero, der beim Scrollen in den About-Slider übergeht, Maus-tracking),
   Motion-Familiarität (Motion für Subtiles, GSAP für Großes), responsive
   + performant per Next.js. Das Ziel „Job in Award-Agentur“ als
   Design-Brief mit jeder Entscheidung (Palette aus Tailwind-Zinc/Neutral/
   Stone, Swiss-Font Sands via Fontshare, Papier-Wireframes). Nr. 97.

## 10. Pre-Launch-Checkliste (aus allen 150 Videos)

- [ ] **Heißt die Seite in 10 s, wer/was/warum?** Value Prop als H1, CTA,
      Social Proof direkt dabei; Mobile destilliert auf EINE Kernaktion.
      (Nr. 97, 108, 146)
- [ ] **Hierarchie ohne Anstrengung?** Squint-Test OK, Gruppen über Nähe,
      Abstände in 4er-Schritten, Innen < Außen, optische Korrekturen.
      (Nr. 80, 107, 132)
- [ ] **Type System?** Labels ≠ Paragraphen, Basis 16, Inkremente/Scale
      dokumentiert, Leading nach Textmenge, Tracking nach Größe/Gewicht,
      1–2 Fonts, Rags/Widows geprüft, echte Zeichen (×, „ “). (Nr. 133, 134)
- [ ] **Farbe bestand den Test?** Value-Kontrast geprüft, ≤2–3 Hues,
      WCAG AA 4,5:1 mit Tool (ColorSafe o. ä.), semantische Namen.
      (Nr. 84, 135)
- [ ] **Tokens/Components dokumentiert?** Primitives nicht publiziert,
      Semantic/Mapped vorhanden, Modes (Light/Dark) + Responsive-Collection,
      Component-Doku mit Status/Prime/Anatomy/Edge Cases/Examples.
      (Nr. 120, 143, 144)
- [ ] **KI-Workflow sauber?** Skills mit explizitem Trigger, Beispiele statt
      Einzeiler, Evals/Memory wo sinnvoll, Fundament vor Generierung,
      Etappen statt Big-Bang, Endkontrolle durch Mensch. (Nr. 102, 126, 127)
- [ ] **Animationen performant?** Nur Transform/Opacity, FLIP für Layout-
      Wechsel, ScrollTrigger function-based + invalidateOnRefresh,
      Page-Transitions mit Exit UND Entry, keine Shadows/Filter-Flut.
      (Nr. 112, 114, 125, 136)
- [ ] **Forms barrierefrei?** Eine Spalte, top Labels, nie Placeholder-als-
      Label, Fehler inline unter Feld auf Blur, Feldlänge = Eingabelänge,
      primärer Button rechts, kein Reset, optional markieren statt required.
      (Nr. 140, 141)
- [ ] **Tastatur-Test gemacht?** Maus weg, Top-Tasks + Fehlerfälle,
      Focus sichtbar (Kontrast!), keine Traps, logische Tab-Reihenfolge,
      Escape gibt Fokus zurück, Skip-Links vorhanden. (Nr. 123, 147)
- [ ] **Performance gemessen?** LCP ≤2,5 s (Ketten/Preload/fetchpriority
      AVIF-resized), CLS ≤0,1 (aspect-ratio, Font-Matching, Critical CSS),
      Interaktion (Worker-Auslagerung), Bilder responsive (srcset/CDN),
      Fonts minimal selbst/hostend. (Nr. 96, 122, 145)
- [ ] **Keine Dark Patterns?** Keine Confirmshaming/Misdirection/
      versteckten Gebühren, klare CTAs mit Ergebnisworten, ehrliche
      Defaults. (Nr. 118, 141)
- [ ] **Share- und Lade-Oberfläche?** Open-Graph-Image gesetzt, Ladezeit
      <30 s selbstverständlich, <3 s angestrebt, Hero trägt die Arbeit
      sofort. (Nr. 100, 146)

---

*Erstellt aus der 150-Video-Recherche (Phase 2). Ausführliche Einzelanalysen:
`notes/BLOCK1–6_NOTES.md`, Index: `videos.csv`. Diese Datei ist die
verdichtete Arbeitsversion; die eigene Skill im Bundle (`weltklasse-
webdesign`) ist die ausführbare Kurzform.*
