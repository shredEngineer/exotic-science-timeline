# Übergabe · Exotic Science Timeline

Der Branch `redesign/publication-journal` verbindet die Timeline gestalterisch mit der Hauptseite von Advanced Rediscovery. Der Einstieg kombiniert die Zeitspanne, den Forschungsgegenstand und vier aus dem Korpus berechnete Kennzahlen. Navigation, Quellenverweise, Diagramm, Filter, Referenztabellen und Fußzeile verwenden die Farben und typografische Hierarchie des Forschungsjournals.

## Vorschau

Die [lokale Timeline](http://127.0.0.1:3101/) läuft als temporärer Benutzerdienst `ar-journal-timeline-preview.service`. Die [lokale Hauptseite](http://127.0.0.1:3100/) enthält den animierten Torus sowie die Simulatoren. Beide Repositories verwenden den lokalen Branch `redesign/publication-journal`.

Für Änderungen am Design [viewer/template.html](viewer/template.html) bearbeiten. Die Schriftdateien liegen unter `viewer/assets/fonts/`. Danach im Timeline-Repository ausführen:

```bash
python3 tools/build.py --local-preview
```

Der Server liefert den aktualisierten Ordner `dist/` nach dem Neuladen aus. Falls der Dienst beendet ist, lässt sich die Vorschau im Repository mit `python3 -m http.server 3101 --bind 127.0.0.1 --directory dist` neu starten. Zum Beenden des Benutzerdienstes dient `systemctl --user stop ar-journal-timeline-preview.service`.

Der Standardbuild mit `python3 tools/build.py` setzt die öffentlichen Navigationsziele. Für den verknüpften lokalen Build verweist die Navigation zur Hauptseite auf Port 3100. Datenpflege, Vokabular und Publikationsprüfungen sind im [README](README.md) beschrieben.

## Prüfung

Die Datenprüfungen `check-persons.py`, `check-coordinates.py` und `check-overlay.py` sowie der statische Build wurden ausgeführt. Die Browserprüfung umfasst Darstellung bei 390 und 1440 Pixeln, Textsuche, Öffnen eines Datensatzes, Zurücksetzen der Suche, Diagrammzoom und die Navigation zum lokalen Publikationsarchiv.
