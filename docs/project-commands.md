# Projektbefehle und deterministisches Wiederladen

Stand: 2. Dezember 2026. Geprüft wurde die tatsächlich erzeugte `project/`-Mappe aus der [Lexikonkorrektur](project-generation.md): 16 Zustände, 1024 Achsen und zwei Regeln.

## Vorgehen

Der neue [Test](../tests/test_project_commands.py) startet für jeden CLI-Aufruf einen eigenen Bruce-Prozess. Jeder Prozess lädt die Projektdateien erneut über `load_project()`. Er vergleicht Exit-Code, Standardausgabe und Fehlerausgabe über jeweils drei Aufrufe. Alle Exporte werden ausschließlich in einem temporären Verzeichnis geschrieben; die SHA-256-Werte sämtlicher Projektdateien werden vor und nach dem Test verglichen.

Die Erwartungswerte werden in Python aus den JSON-Eingaben nachgerechnet, ohne die C++-Rechenfunktionen aufzurufen. Es wurde kein Fehler im produktiven C++-Code gefunden; geändert wurden der Test, seine CTest-Einbindung und die Dokumentation.

## Ergebnisse

| Befehl/Fall | Erwartung und beobachtetes Ergebnis | Wiederladen |
|---|---|---|
| `mix 9 11` | 1024 Koordinaten; jede entspricht dem achsenweise berechneten Mittelwert mit Rundung gegen null und Begrenzung auf die Achsenskalierung | Alle drei Ausgaben bytegleich |
| `distance 9 11` | L1-Distanz **6917531**, unabhängig aus den Ausgangsvektoren berechnet | Alle drei Ausgaben bytegleich |
| `allowed 9 11` | `Not allowed by any rule.`, Exit 0: gültige Prüfung mit negativem Regelergebnis | Alle drei Ausgaben bytegleich |
| `allowed 9 9` | `Allowed by RuleIDs: 1,2`, Exit 0 | Alle drei Ausgaben bytegleich |
| `dump --out DATEI` | Gültiges JSON mit **190702 Bytes**, 1024 Achsen und 16 vollständigen Zuständen | Drei verschiedene Ausgabedateien bytegleich |

Die ersten acht Koordinaten von `mix 9 11` sind `[-1081, 2478, -6195, 1517, -741, 6573, -125, 2717]`. Der SHA-256-Wert seiner vollständigen Standardausgabe lautet `0ef78cf4c0d8c2bebe4d79d77753bdb596044435e654709eb51186978f5b7af4`. Die Ausgabe enthält zusätzlich den gegen die Eingangswerte geprüften `Collapse-to-neutral`-Wert.

Der SHA-256-Wert aller drei Dump-Dateien ist:

```text
38b5c14257a4b5bf097166340d04b20cdb207d541d13804ebe8361f8e5056150
```

Diese Werte gelten für den geprüften Projektbestand. Eine absichtliche Änderung an Projektdateien oder Ausgabeformaten kann sie verändern.

## Umfang der Prüfung

Für `mix` und `distance` werden die Paare `(1,2)`, `(2,1)`, `(9,11)`, `(11,9)`, `(1,1)`, `(9,9)`, `(1,9)` und `(9,9999)` geprüft. Damit sind Buchstaben und Ziffern, vertauschte Reihenfolge, Selbstbezug, verschiedene Cores sowie eine unbekannte ID abgedeckt. Bei gleichen IDs ergibt `mix` den ursprünglichen Vektor und `distance` null. Verschiedene Cores werden bei diesen beiden Befehlen mit Exit 3 und `Core mismatch (strict)` abgewiesen; die unbekannte ID mit Exit 2. Alle Fehlerausgaben bleiben nach dem Wiederladen identisch.

Für `allowed` werden **alle 256 geordneten Zustandspaare** jeweils dreimal ausgeführt und mit den Schwellwerten sämtlicher Achsen verglichen. 16 Selbstübergänge sind von beiden Regeln erlaubt; die 240 Übergänge zwischen unterschiedlichen Zuständen nicht. Die Regeln verlangen auf jeder einzelnen Achse höchstens 2000 beziehungsweise 1000 Differenz. Die pseudozufälligen Vektoren dieser Mappe erfüllen das bei keinem unterschiedlichen Paar. Ein Wechsel zwischen unterschiedlichen Cores ist ebenfalls nicht erlaubt. Die zusätzliche unbekannte ID wird kontrolliert mit Exit 2 abgewiesen.

Beim Dump werden Core-Namen, Achsenlabels und Skala, alle Zustandskoordinaten, Regeln, das 5×5-Raster und die exportierten erlaubten Übergänge geprüft ([io_export_json.cpp](../src/io_export_json.cpp), `export_json()`). Die leeren Kantenlisten entsprechen hier den 240 abgewiesenen Übergängen; der Export lässt Selbstübergänge ausdrücklich aus. Jeder Zustand erscheint an der erwarteten Rasterposition. Keine Projektdatei wurde verändert.

`mix` berechnet eine Ausgabe und legt keinen neuen persistenten Zustand an. Das hier geprüfte Wiederladen bezieht sich auf die vollständige Projektmappe in einem neuen Prozess; ein Import der Dump-Datei als neue Projektmappe ist damit nicht geprüft.

## Befehle und Verifikation

```bash
python3 -B tests/test_project_commands.py build/core-debug/brucev4
ctest --preset core-debug
ctest --preset auth-local-release
```

Der direkte Testlauf bestand mit **4/4 Python-Testfällen**, Exit 0, in 21,43 s. Er führte 822 CLI-Prozesse aus. Die [CMake-Einbindung](../CMakeLists.txt) heißt `project_commands` und ist bei vorhandenem Python-Interpreter in beiden Profilen aktiv.

| Suite | Exit | Bestanden | Fehlgeschlagen / übersprungen | Dauer |
|---|---:|---:|---|---:|
| `ctest --preset core-debug` | 0 | 3/3 Testziele | 0 / 0 | 22,84 s |
| `ctest --preset auth-local-release` | 0 | 22/22 Testziele | 0 / 0 | 44,55 s |

Beide Läufe enthalten `project_generation` und `project_commands`; im Core-Debug-Profil bleiben die ursprünglichen `assert`-Prüfungen aktiv. Die vier neuen Testfälle bestanden in beiden Profilen. Die deutlich kürzere Laufzeit des Befehlschecks im Release-Profil ist eine Einzelbeobachtung, kein kontrollierter Leistungsvergleich.

Die Profile wurden neu konfiguriert und gebaut, jeweils mit Exit 0. Das lokale Auth-Profil verwendet die offiziellen Libsodium-Header; die Compile-/Link-Prüfung war erfolgreich. Es wurden keine zusätzlichen Pakete installiert und keine Sanitizer-/Fuzz-Kampagnen wiederholt.
