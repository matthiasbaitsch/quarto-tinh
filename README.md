# quarto-tinh

Quarto-Extensions für Lehrunterlagen: Folien, Skript und Aufgabenblätter. Der Name kommt vom vietnamesischen *tính* (rechnen).

Die Extensions liefern nur Layout und Stil. Lösung, Gerüst und Notebooks zu Aufgaben macht [loi-moi](https://github.com/matthiasbaitsch/quarto-loi-moi). Logo (und später ggf. Farben) kommen aus der `_brand.yml` des Projekts, Autor, Untertitel, Fußzeile usw. aus dessen Metadaten.

## Einbinden

```bash
quarto add matthiasbaitsch/quarto-tinh      # einmal, Ordner _extensions/ einchecken
quarto update matthiasbaitsch/quarto-tinh   # später aktualisieren
```

Dann das Format in `_quarto.yml` oder im Dokument wählen:

```yaml
format:
  tinh-slides-revealjs: default
```

Eigene Optionen in `_quarto.yml` überschreiben die der Extension.

## Formate

| Zweck         | Format                   | Ausgabe                                         |
|---------------|--------------------------|-------------------------------------------------|
| Folien        | `tinh-slides-revealjs`   | HTML (revealjs)                                 |
|               | `tinh-slides-typst`      | PDF (Typst, touying)                            |
| Skript        | `tinh-notes-html`        | HTML mit Inhaltsverzeichnis                     |
|               | `tinh-notes-pdf`         | PDF (LaTeX) mit Index                           |
|               | `tinh-notes-typst`       | PDF (Typst, orange-book), nur für Books         |
| Aufgabenblatt | `tinh-assignments-html`  | HTML                                            |
|               | `tinh-assignments-typst` | PDF (Typst)                                     |

## Beispiele

Die Beispiele in `examples/` werden bei jedem Push auf `main` gerendert und auf GitHub Pages veröffentlicht. Sie nutzen die Brand der Hochschule Bochum ([hsbo-brand](https://github.com/matthiasbaitsch/hsbo-brand)).

| Beispiel                                       | HTML | PDF |
|------------------------------------------------|------|-----|
| Folien (`slides.qmd`)                          | [revealjs](https://matthiasbaitsch.github.io/quarto-tinh/examples/slides.html) | [Typst](https://matthiasbaitsch.github.io/quarto-tinh/examples/slides.pdf) |
| Skript (`notes.qmd`)                           | [HTML](https://matthiasbaitsch.github.io/quarto-tinh/examples/notes.html) | [LaTeX](https://matthiasbaitsch.github.io/quarto-tinh/examples/notes.pdf) |
| Aufgaben (`assignments.qmd`)                   | [HTML](https://matthiasbaitsch.github.io/quarto-tinh/examples/assignments.html) | [Typst](https://matthiasbaitsch.github.io/quarto-tinh/examples/assignments.pdf) |
| Aufgaben mit Literatur (`assignments-bib.qmd`) | [HTML](https://matthiasbaitsch.github.io/quarto-tinh/examples/assignments-bib.html) | [Typst](https://matthiasbaitsch.github.io/quarto-tinh/examples/assignments-bib.pdf) |
| Makros in Folien (`macros.qmd`)                | [revealjs](https://matthiasbaitsch.github.io/quarto-tinh/examples/macros-slides.html) | [Typst](https://matthiasbaitsch.github.io/quarto-tinh/examples/macros-slides.pdf) |
| Makros im Skript (`macros.qmd`)                | [HTML](https://matthiasbaitsch.github.io/quarto-tinh/examples/macros-notes.html) | [LaTeX](https://matthiasbaitsch.github.io/quarto-tinh/examples/macros-notes.pdf) |
| Makros in Aufgaben (`macros.qmd`)              | [HTML](https://matthiasbaitsch.github.io/quarto-tinh/examples/macros-assignments.html) | [Typst](https://matthiasbaitsch.github.io/quarto-tinh/examples/macros-assignments.pdf) |

## Schreiben

### Hervorhebungen

| Eingabe                      | Ergebnis                              |
|------------------------------|---------------------------------------|
| `[Begriff]{.neuerbegriff}`   | neuer Begriff, dunkelrot              |
| `[range]{.eng}`              | englischer Begriff, kursiv            |
| `[]{.inhalt}`                | Abschnitte als Aufzählung, nur Typst  |
| `[]{.ja}`, `[]{.nein}`       | grüner Haken, rotes Kreuz             |
| `[]{.down20}` usw.           | vertikaler Abstand, nur auf Folien    |

Gilt in allen Formaten außer `tinh-assignments-typst`. Abstände: Typst `.down5`, `.down10` bis `.down50` und ebenso `.upN`, revealjs weitere Werte. Definitionen (`#def-`) und Beispiele (`#exm-`) bekommen im Skript einen Kasten, `::: {.framed}` setzt im Skript einen Kasten ohne Nummer.

### Formeln und Einheiten

Diese Makros gibt es in allen Formaten:

| Makro                                              | Ergebnis                                 |
|----------------------------------------------------|------------------------------------------|
| `\SI{20}{\metre}`, `\si{\newton}`, `\num{3.5}`     | Wert und Einheit wie bei siunitx         |
| `\metre`, `\newton`, `\pascal`, ...                | Einheiten, siehe `units.tex`             |
| `\kilo`, `\per`, `\squared`, `\tothe{3}`, ...      | Vorsätze und Potenzen                    |
| `\R`                                               | $\mathbb{R}$                             |
| `\mmat{a & b \\ c & d}`                            | Matrix in runden Klammern                |
| `\mtran`                                           | transponiert, $^\top$                    |
| `\wurf{⚁}{⚀}`, `\wurfgrau{⚁}{⚀}`                   | zwei Würfel, farbig oder grau (in Typst schwarz) |

`\SI{…}{…}` darf auch im Fließtext stehen. Im LaTeX-PDF setzt siunitx die Einheiten, sonst die Extension. Ohne die übrigen tinh-Formate: `filters: [tinh-macros]`.

### Grafiken und Logo

- Grafiken stehen zentriert. Ausnahmen: Bilder im Fließtext, Bilder mit eigenem `fig-align`, in revealjs Bilder mit `.absolute` oder `.r-stretch`.
- Das Logo kommt aus der `_brand.yml`: `logo.small` unten rechts auf jeder Folie (Seitenzahl dann unten links), `logo.medium` oben rechts auf Aufgabenblättern (Typst). HTML-Dokumente haben kein Logo.

## Entwicklung

### Beispiele rendern

Die `_quarto.yml` macht das Repository zum Projekt. Quarto findet so die Extensions in `_extensions/`, rendert nur `examples/` und schreibt nach `__output/`.

```bash
quarto render                       # alle Beispiele
quarto render examples/notes.qmd    # ein Beispiel
make clean                          # Ausgaben löschen
```

### Eingebettete Extensions

- `tinh-notes` enthält [quarto-ext/latex-environment](https://github.com/quarto-ext/latex-environment) (MIT, siehe `LICENSE-latex-environment`).
- `tinh-slides-typst` enthält die touying-Bridge [kazuyanagimoto/quarto-touying-typst](https://github.com/kazuyanagimoto/quarto-touying-typst) (MIT, siehe `LICENSE-touying`) in `_extensions/tinh-slides/_extensions/`. Theme und Befehle stehen in `tinh-slides.typ`, Pausen mit `. . .`, Optionen `aspect-ratio` und `handout` wie bei der Bridge.

Beide unverändert. Aktualisieren mit `make update-extensions`, danach sagt `make`, was zu prüfen ist.

### Gemeinsame Teile

- `tinh-common`: Grafiken zentrieren (`center-images.lua`).
- `tinh-macros`: Makros (`math.tex`, `units.tex`, Filter `macros.lua`).

Die Formate binden diese Filter über relative Pfade ein.

### Bekannte Meldungen

- `Cannot read properties of undefined (reading 'Config')` in der Browser-Konsole und beim PDF-Export mit Decktape: Das Reveal-Mathe-Plugin ruft die MathJax-2-API auf, MathJax 4 kennt sie nicht. Harmlos.
