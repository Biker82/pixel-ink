# Pixel Ink

Pixel Ink ist ein Zeichen- und Bildbearbeitungsprogramm für den Browser, das vor allem für die Bedienung mit dem Finger auf dem Smartphone gedacht ist. Es verbindet Pixelbilder und Vektorgrafik auf einer gemeinsamen Zeichenfläche. Die ganze App steckt in einer einzigen Datei, `index.html`.

<p>
  <img src="bilder/zeichnen.png" alt="Zeichenfläche mit ausgewähltem Objekt" width="260">
  <img src="bilder/farbpalette.png" alt="Farbmenü mit Palette" width="260">
</p>

## Funktionen

**Bilder und Dokumente (Menü oben)**
- Bilder (JPG, PNG, GIF, BMP), PDF-Seiten und SVG-Dateien öffnen oder aus der Zwischenablage einfügen
- Dokumentenscanner mit Entzerrung
- Bereich auswählen, zuschneiden, kopieren und Größe ändern
- Maße und Lineale in Pixel, Zentimeter oder Millimeter
- Speichern als PNG, JPG, GIF, BMP, SVG oder PDF; im PDF bleiben Formen und Texte Vektoren

**Zeichnen (Menü unten)**
- Freihandstift, Bézierkurven, Rechteck, Kreis, Linie und Text (Größe in pt, fett, kursiv, unterstrichen)
- Knotenbearbeitung: Punkte und Kurvengriffe verschieben, einfügen, löschen und vereinfachen
- Ebenen anlegen, umbenennen, sortieren, ausblenden und sperren
- Mehrere Objekte mit einem Auswahlrechteck markieren und gemeinsam bearbeiten
- Größe frei oder mit gesperrtem Seitenverhältnis ändern
- Farbpalette mit 120 Farben, freier Farbwahl und HEX-Eingabe
- Rückgängig und Wiederholen, automatisches Speichern im Browser

## Tastaturkürzel

| Kürzel | Wirkung |
| --- | --- |
| Strg+A | Alle Objekte markieren |
| Strg+C / Strg+X / Strg+V | Kopieren / Ausschneiden / Einfügen |
| Strg+D | Duplizieren |
| Entf | Löschen |
| Strg+Z / Strg+Y | Rückgängig / Wiederholen |
| Alt+N | Neues Blatt |
| Strg+O / Strg+S | Öffnen / Speichern |
| Strg+M oder mittlere Maustaste halten | Ansicht verschieben |
| Pfeiltasten | Auswahl um 1 Pixel oder 1 mm bewegen, mit Umschalt zehnfach |
| Enter / Esc | Bézier-Pfad abschließen / abbrechen, Fenster schließen, Auswahl aufheben |
| A, N, S, B, R, K, L, T | Auswahl, Knoten, Stift, Bézier, Rechteck, Kreis, Linie, Text |
| Strg+B / Strg+I / Strg+U | Im Textfenster: Fett / Kursiv / Unterstrichen |
| + / - / 0 / 1 | Vergrößern / Verkleinern / Einpassen / 100 % |

## Starten

`index.html` herunterladen und in einem aktuellen Browser öffnen. Eine Installation ist nicht nötig.

Die Live-Kamera des Scanners verlangt in vielen Browsern eine Adresse mit `https`, zum Beispiel über GitHub Pages.

## Zusammenspiel mit Inkscape

[Inkscape](https://inkscape.org) ist ein freies, umfangreiches Vektorprogramm für den Computer. Pixel Ink speichert SVG-Dateien mit den Ebenenangaben von Inkscape. So lässt sich eine Zeichnung unterwegs auf dem Handy beginnen und am Computer in Inkscape weiterbearbeiten. Umgekehrt kann Pixel Ink SVG-Dateien öffnen; aufwendige Effekte können dabei anders aussehen oder fehlen.

Pixel Ink ist ein eigenständiges Projekt. Es gehört nicht zum Inkscape-Projekt und enthält keinen Code daraus.

## Datenschutz

Zeichnungen und Bilder bleiben im Browser und werden nirgendwohin hochgeladen. Nur beim Öffnen einer PDF-Datei lädt die App das Modul [PDF.js](https://mozilla.github.io/pdf.js/) aus dem Internet (jsDelivr oder unpkg).

Gespeicherte SVG-Dateien enthalten eingefügte Fotos vollständig.
