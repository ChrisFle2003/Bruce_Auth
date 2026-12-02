# Lexikonkorrektur und vollständige Projektgenerierung

Stand: 2. Dezember 2026. Folgearbeit zur [Repository-Aufräumaktion](repository-layout.md).

## Doppelbelegung sinnvoll auflösen

Das ursprüngliche [Lexikon](../project/lexicon/lexicon.json) enthielt `A` bis `F` sowie die Folge `1, 2, 5, 4, 5, 6, 7, 8, 9, 0`. Aus der Reihenfolge ergibt sich als kleinste sinnvolle Korrektur: Der erste Eintrag `5` mit Zustands-ID 9 wird zu `3`; der zweite mit ID 11 bleibt `5`. Es wurden weder IDs neu vergeben noch Begriffe entfernt. Nun gibt es 16 eindeutige Begriffe, darunter jede Dezimalziffer genau einmal.

Der unveränderte Vorzustand liegt unter [lexicon-before-correction.json](../archive/2026-12-02/project/lexicon-before-correction.json). Die Korrektur verändert genau ein Byte im ursprünglichen Lexikon. Der [Generator vor der Korrektur](../archive/2026-12-02/tools/generate_lexicon_vectors-before-project-fix.py) ist ebenfalls gesichert.

## Zwei zusätzliche Generatorfehler

Die Untersuchung der tatsächlichen Erzeugung fand zwei weitere Hindernisse in [generate_lexicon_vectors.py](../tools/generate_lexicon_vectors.py):

| Ursache | Reproduktion vor dem Fix | Korrektur |
|---|---|---|
| `classify_term()` liefert für Ziffern Core-ID 3 und für sonstige Zeichen 4, aber `CORE_DEFINITIONS` enthielt nur 1 und 2 | Reines Ziffernlexikon endet mit `IndexError` bei `cores[0]`; gemischte Buchstaben/Ziffern referenzieren einen nicht definierten Core | Fehlende Definitionen 3 (`LEXICON_DIGIT`) und 4 (`LEXICON_OTHER`) ergänzt; vorhandene IDs und Namen bleiben erhalten |
| `_manifest_files()` verlangte bei jedem `--apply` bereits vorhandene Manifeste | Eine neue Mappe mit zwei gültigen Buchstaben endet mit `missing states manifest`, bevor eine Datei erzeugt werden kann | Bei fehlendem Manifest werden die erzeugten Standarddateien validiert. Vorhandene Manifeste bleiben maßgeblich und werden nicht überschrieben |

Die Standarddateien heißen `states.json`, `rules.json`, `projections.json` und `field_1.json` in ihren jeweiligen Verzeichnissen. Neue Manifestdateien sind zum Laden der Standardmappe nicht nötig: Der v4-Loader lädt ohne Zustandsmanifest die `states/states.json` und liest `rules/rules.json` direkt ([io_project_load.cpp](../src/io_project_load.cpp), `load_project()`).

## Zuerst fehlgeschlagene Regressionstests

Der neue [Integrationstest](../tests/test_project_generation.py) führte den echten Python-Generator und den vorhandenen C++-Loader zunächst vor den Änderungen aus:

```bash
python3 -B tests/test_project_generation.py build/core-debug/brucev4
```

Ergebnis: Exit 1, **drei fehlgeschlagene Testfälle**. Die gemeldeten Ursachen waren die doppelte `5`, die fehlende Core-Definition beim Ziffernlexikon und das fehlende Manifest in einer neuen Mappe. Nach der Korrektur wurden zusätzlich die Erhaltung vorhandener aktiver Zusatzdateien sowie die Ablehnung einer inkompatiblen Vektorlänge vor Schreibzugriffen geprüft.

Die abschließenden fünf Testfälle prüfen:

- Das mitgelieferte Lexikon erzeugt alle sechs Buchstaben und zehn Ziffern mit erhaltenen Zustands-IDs; der echte Bruce-Loader lädt 16 Zustände und zwei Regeln.
- Ein reines Ziffernlexikon kann ohne Schreibzugriff vorgerechnet werden und definiert den referenzierten Core.
- Eine neue Mappe ohne Manifeste lässt sich erzeugen, erneut erzeugen und wieder laden. Die wiederholte Erzeugung liefert identische Nutzdateien und sichert ihre Vorfassungen.
- Ein vorhandenes Zustandsmanifest mit zusätzlichem Zustand 99 bleibt unverändert; Bruce lädt diesen Zustand mit.
- Ein vorhandenes Manifest mit einer 3D-Datei wird beim geplanten 1024D-Import vor jeder Ausgabe kontrolliert abgewiesen.

Der erfolgreiche Export wird außerdem als JSON gelesen und auf 1024 Achsen, 16 vollständige Vektoren im Bereich ±10000 und unveränderte Koordinaten gegenüber der generierten Zustandsdatei geprüft. Alle Testprojekte liegen in temporären Verzeichnissen. Der Test ist in [CMakeLists.txt](../CMakeLists.txt) als `project_generation` eingebunden, wenn Python 3 verfügbar ist.

## Tatsächlich erzeugte Projektmappe

```bash
python3 -B tools/generate_lexicon_vectors.py --project project --dimensions 1024 --scale 10000 --seed 42 --apply
```

Exit 0. Sieben Dateien wurden erzeugt: `axes/axes.json`, `cores/cores.json`, `states/states.json`, `rules/rules.json`, `projections/projections.json`, `fields/field_1.json` und `meta/viewer.json`. Die Mappe enthält 16 Zustände mit je 1024 Integerkoordinaten, die aktiven Cores 2/3 sowie zwei Regeln. Der erste Lauf fand keine alten generierten Dateien vor; sein Sicherungsverzeichnis `project/backups/lexicon-vector-generator/20261202T115311513839Z/` enthält deshalb keine alten Nutzdateien. Das Lexikon wurde separat gesichert.

Echte Aufrufe auf der erzeugten Repository-Mappe:

| Befehl | Exit | Ausgabe |
|---|---:|---|
| `./build/core-debug/brucev4 --project project validate` | 0 | `OK` |
| `./build/core-debug/brucev4 --project project info` | 0 | 1024 Achsen, 16 Zustände (`last_id=16`), zwei Regeln |
| `./build/core-debug/brucev4 --project project list-states` | 0 | Alle IDs von 1 bis 16 genau einmal |
| `./build/core-debug/brucev4 --project project distance 9 11` | 0 | `L1 distance: 6917531` |

## Abschließende Suite

| Prüfung | Ergebnis |
|---|---|
| `cmake --preset core-debug` / `cmake --build --preset core-debug -j2` | Je Exit 0 |
| `ctest --preset core-debug` | Exit 0; **2/2 Testziele bestanden**, 0 fehlgeschlagen, 0 übersprungen; 0,43 s |
| `cmake --preset auth-local-release` / `cmake --build --preset auth-local-release -j2` | Je Exit 0; offizielle lokale Libsodium-Header und Compile-/Link-Prüfung erfolgreich |
| `ctest --preset auth-local-release` | Exit 0; **21/21 Testziele bestanden**, 0 fehlgeschlagen, 0 übersprungen; 40,01 s |

`project_generation` umfasst fünf Python-Testfälle und verwendet jeweils den C++-Loader des gewählten Profils. Sanitizer- und Fuzz-Kampagnen wurden für diese Python-/Datenänderung nicht wiederholt; der Auth-Code blieb unverändert. Bedienung und aktuelle Mappe sind in der [Projekt-README](../project/README.md) dokumentiert.

Die anschließende [Befehls- und Wiederladeprüfung](project-commands.md) ergänzt `project_commands` und dokumentiert die neueren vollständigen Ergebnisse (3/3 beziehungsweise 22/22 Testziele).

## Reichweite

Die Mappe ist für den vorhandenen numerischen Bruce-v4-Loader vollständig und nachweislich ladbar. Dieser Loader wertet Achsen, Zustände, Regeln, optionale Core-Namen und die Viewer-Konfiguration aus. Die zusätzlichen Projektions-/Felddateien werden vom Generator angelegt, aber von diesem Loader nicht ausgewertet. Das ist keine Prüfung aller JSON-Schemas oder künftiger Router-/Viewer-Funktionen. Die erzeugten Koordinaten sind reproduzierbare Pseudozufallswerte, keine semantisch trainierten Embeddings; Auth v1 verwendet diese Projektmappe nicht.
