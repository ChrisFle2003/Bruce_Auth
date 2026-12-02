# Erzeugte BRUCE-Projektmappe

Stand: 2. Dezember 2026. Diese Mappe enthält ein korrigiertes Lexikon mit 16 eindeutigen Begriffen (`A` bis `F`, `1` bis `9` und `0`) sowie die daraus erzeugten Projektdateien. Die erste frühere `5` in der Ziffernfolge war eine Doppelbelegung anstelle von `3`: Zustands-ID 9 gehört nun zu `3`, die echte `5` behält ID 11. Alle Zustands-IDs bleiben erhalten.

| Datei | Inhalt |
|---|---|
| `lexicon/lexicon.json` | Eindeutige Zuordnung von Begriffen zu Zustands-IDs |
| `axes/axes.json` | 1024 Dimensionen mit Skala −10000 bis +10000 |
| `states/states.json` | 16 deterministische Integervektoren, Seed 42 |
| `cores/cores.json` | Aktive Cores 2 (Buchstaben) und 3 (Ziffern) |
| `rules/rules.json` | Zwei Regeln mit 1024 Schwellwerten |
| `meta/viewer.json` | Ansicht der Achsen 0/1 auf einem 5×5-Raster |
| `projections/projections.json` | Zwei achsenbasierte Projektionen |
| `fields/field_1.json` | Feldbeschreibung für den ersten aktiven Core |

Vom Repository-Hauptverzeichnis laden:

```bash
./build/core-debug/brucev4 --project project validate
./build/core-debug/brucev4 --project project info
./build/core-debug/brucev4 --project project distance 9 11
./build/core-debug/brucev4 --project project mix 9 11
./build/core-debug/brucev4 --project project allowed 9 11
./build/core-debug/brucev4 --project project dump --out build/project-dump.json
```

Geprüft: `validate` meldet `OK`; `info` zeigt 1024 Achsen, 16 Zustände und zwei Regeln. Der aktuelle v4-Loader liest Achsen, Zustände, Regeln, Core-Namen und Viewer-Konfiguration. Die zusätzlichen Projektions-/Felddateien werden erzeugt, aber von diesem Loader nicht ausgewertet.

`mix`, `distance`, `allowed` und `dump` wurden jeweils nach erneutem Laden verglichen. Die Ergebnisse waren identisch; Details, Rechenprüfungen und Export-Prüfsumme stehen im [Befehlsprüfbericht](../docs/project-commands.md). Für `9 → 11` lässt keine der vorhandenen Regeln den Übergang zu; das ist ein gültiges negatives Regelergebnis. `mix` berechnet seinen Ausgabevektor ohne eine Zustandsdatei zu verändern.

Vorschau beziehungsweise erneutes Erzeugen:

```bash
python3 -B tools/generate_lexicon_vectors.py --project project
python3 -B tools/generate_lexicon_vectors.py --project project --dimensions 1024 --scale 10000 --seed 42 --apply
```

`--apply` ersetzt die sieben erzeugten Dateien und sichert bereits vorhandene Fassungen unter `backups/lexicon-vector-generator/`. Der erste Lauf fand keine alten Vektordateien vor; sein Sicherungsverzeichnis ist deshalb leer. Das ursprüngliche Lexikon ist separat unter [lexicon-before-correction.json](../archive/2026-12-02/project/lexicon-before-correction.json) erhalten. Details und Regressionstests: [Prüfbericht](../docs/project-generation.md).

Die Vektoren sind reproduzierbare Pseudozufallswerte, keine semantisch trainierten Embeddings. Auth v1 verwendet diese Projektmappe nicht.
