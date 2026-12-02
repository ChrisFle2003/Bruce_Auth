# Repository-Struktur und Aufräumprotokoll

Stand: 2. Dezember 2026. Einordnung nach Aufgabe und belegtem Stand, nicht allein nach Dateialter. Der aktuelle C++-Quellcode wurde nicht verschoben; die bisherigen Build-Bäume wurden vollständig erhalten. Es wurden keine vorhandenen Projekt- oder Auth-Nutzerdaten verändert und keine Pakete installiert.

## Bereinigter Baum

```text
Bruce_v4-main/
├── README.md                 Einstieg und geprüfte Build-Befehle
├── CMakeLists.txt            Bestehende Ziele
├── CMakePresets.json         Neue Linux-Profile unter build/
├── CMakeSettings.json        Bestehende optionale Visual-Studio-Konfiguration
├── include/bruce/            Öffentliche C++-Header: core, io, observer, auth
├── src/                      Core, I/O, CLI und auth/
├── tests/                    Core-Test und auth/
├── bench/                    C++-Benchmarks
├── tools/                    Unterstützende Python-Skripte
├── io/schema/                JSON-Formatreferenzen
├── project/                  Korrigiertes Lexikon und erzeugte Projektdateien
├── docs/
│   ├── README.md             Dokumentationsindex
│   ├── repository-layout.md  Diese Übersicht
│   └── auth/
│       ├── README.md         Bedienung
│       ├── protocol.md       Protokoll
│       ├── security.md       Schutzversprechen und Grenzen
│       ├── power-loss-preparation.md  Offener Prüfplan
│       └── history/          Datierte Nachweise und Entwicklungsverlauf
├── local-deps/libsodium/     Bereits vorhandene lokale offizielle Paketinhalte
├── build/                    Neu konfigurierte aktuelle Builds
│   ├── core-debug/
│   └── auth-local-release/
└── archive/2026-12-02/
    ├── README.md             Archivhinweise
    ├── move-manifest.json    Pfadzuordnung, Prüfsummen und Symlinkziele
    ├── docs/README-preview.md  Unveränderte frühere Startseite
    └── builds/               Fünf bisherige Build-Bäume samt Logs
```

## Was gilt als aktuell, historisch oder unvollständig?

- **Aktuell:** alle Quellen unter `src/` und `include/`, Tests und C++-Benchmarks. Es wurde kein anhand des Alters vermuteter Legacy-Code entfernt. Verschiedene Core-/Auth-Bereiche bleiben im vorhandenen CMake-Aufbau verbunden.
- **Unterstützend:** `tools/`, `io/schema/` und die optionale Windows-Konfiguration. `dump.schema.json` und `dump_v4.schema.json` repräsentieren verschiedene Formatstände; ohne Migrationsnachweis wird keine davon gelöscht oder als unbenutzt behauptet.
- **Historisch:** Prüfberichte dokumentieren bestimmte damalige Läufe. Fehlerkorrekturen darin können weiterhin relevant sein; die dortigen Testzahlen gelten nur für den genannten Stand. Der Implementierungsverlauf ist kein aktueller Startleitfaden.
- **Erzeugte Projektmappe:** Nach der Aufräumaktion wurde der erste doppelte Begriff `5` bei Zustands-ID 9 zu `3` korrigiert. Sieben Projektdateien sind nun erzeugt und mit Bruce geladen. Die [Folgeprüfung](project-generation.md) beschreibt die Änderung; der ursprüngliche Lexikonbestand bleibt im Archiv erhalten. Die früher leeren, noch nicht verwendeten Unterverzeichnisse bleiben erhalten.
- **Geplant:** `docs/auth/power-loss-preparation.md` ist Vorbereitung und kein erfolgreich absolvierter Stromausfalltest.
- **Erzeugt/lokal:** `build/`, die archivierten Build-Bäume und `local-deps/libsodium/` gehören nicht zum handgepflegten Quellcode. `.gitignore` schließt diese Binärbestände und Python-Zwischenstände aus.

## Alte und neue Pfade

Alle relativen Pfade beziehen sich auf das Repository-Hauptverzeichnis.

| Vorher | Jetzt | Einordnung |
|---|---|---|
| `build/` | `archive/2026-12-02/builds/build/` | Bisheriger Core-Build |
| `build-auth-official/` | `archive/2026-12-02/builds/build-auth-official/` | Bisheriger Auth-Release samt Nachweisen |
| `build-auth-official-ubsan/` | `archive/2026-12-02/builds/build-auth-official-ubsan/` | Bisheriger UBSan-Build |
| `build-auth-asan/` | `archive/2026-12-02/builds/build-auth-asan/` | Bisheriger ASan-Build |
| `build-auth-tsan/` | `archive/2026-12-02/builds/build-auth-tsan/` | Bisheriger TSan-Build |
| `build-auth-deps/` | `local-deps/libsodium/` | Weiter benötigte lokale Abhängigkeit |
| `generate_lexicon_vectors.py` | `tools/generate_lexicon_vectors.py` | Weiter verwendbares Werkzeug |
| `benchmark.py` | `tools/benchmark_windows.py` | Windows-Werkzeug mit festem Programmpfad |
| `docs/auth/verification.md` | `docs/auth/history/verification.md` | Historischer Testbericht |
| `docs/auth/production-audit.md` | `docs/auth/history/production-audit.md` | Historischer Testbericht |
| `docs/auth/resource-audit.md` | `docs/auth/history/resource-audit.md` | Historischer Testbericht |
| `docs/auth/lock-audit.md` | `docs/auth/history/lock-audit.md` | Historischer Testbericht |
| `docs/auth/stress-audit.md` | `docs/auth/history/stress-audit.md` | Historischer Testbericht |
| `docs/auth/legacy-lock-recovery.md` | `docs/auth/history/legacy-lock-recovery.md` | Befunde und Wiederherstellungsverfahren |
| `docs/auth/implementation.md` | `docs/auth/history/implementation.md` | Entwicklungsverlauf |
| Frühere `README.md` | `archive/2026-12-02/docs/README-preview.md` | Unveränderte Kopie; neue Startseite am ursprünglichen Ort |

Die [Dateiliste mit Prüfsummen](../archive/2026-12-02/move-manifest.json) macht die Ablage nachvollziehbar. Relative Markdown-Verweise in den verschobenen Fachtexten wurden an die neue Tiefe angepasst. Alte Befehlszeilen und Logpfade innerhalb der historischen Berichte bleiben als damalige Aufzeichnungen erhalten; sie sind über diese Tabelle auflösbar. Die unveränderte archivierte Startseite ist ein historisches Original und wird nicht als aktuelle Linknavigation verwendet.

## Builds nach dem Umzug

CMake-Caches enthalten absolute Pfade. Die verschobenen alten Build-Bäume deshalb nicht direkt neu bauen oder mit `ctest` starten. Neue Profile erzeugen unabhängige Builds unter `build/`:

```bash
cmake --preset core-debug
cmake --build --preset core-debug -j2
ctest --preset core-debug

cmake --preset auth-local-release
cmake --build --preset auth-local-release -j2
ctest --preset auth-local-release
```

`auth-release` verwendet systemweit bereitgestellte Libsodium-Entwicklungsdateien. `auth-local-release` verwendet die bereits vorhandenen x86-64-Dateien dieser Arbeitskopie unter `local-deps/libsodium/`. Die Profile setzen keine Geheimnisse. Die CMake-Zieldefinitionen und die Auth-Pipeline wurden bei dieser Aufräumaktion nicht geändert.

## Verifikation dieser Strukturänderung

Die folgende Tabelle dokumentiert den Stand **der Aufräumaktion vor der anschließenden Lexikonkorrektur**. Aktueller Projektstatus und neuere Testzahlen stehen in der [Folgeprüfung](project-generation.md).

| Prüfung | Ergebnis |
|---|---|
| `cmake --list-presets` | Exit 0; drei Profile erkannt |
| `cmake --preset core-debug` und `cmake --build --preset core-debug -j2` | Je Exit 0; frischer Core-Build |
| `ctest --preset core-debug` | Exit 0; 1/1 bestanden, 0 fehlgeschlagen, 0 übersprungen; Assertions aktiv |
| `cmake --preset auth-local-release` und `cmake --build --preset auth-local-release -j2` | Je Exit 0; frischer Build mit offiziellen Libsodium-Headern; Compile-/Link-Prüfung erfolgreich |
| `ctest --preset auth-local-release` | Exit 0; 20/20 bestanden, 0 fehlgeschlagen, 0 übersprungen; 26,11 s |
| `./build/auth-local-release/bruce-auth --help` | Exit 0; CLI am neuen Ort erreichbar |
| `python3 -B tools/generate_lexicon_vectors.py --help` | Exit 0; verschobenes Werkzeug erreichbar |
| Generator-Vorschau mit zwei eindeutigen künstlichen Begriffen in temporärem Verzeichnis | Exit 0; 1024 Dimensionen, zwei Zustände; ausschließlich die Eingabedatei blieb vorhanden |
| `python3 -B tools/generate_lexicon_vectors.py --project project` | Erwarteter Exit 2; vorhandene doppelte Belegung von `5` kontrolliert abgewiesen; keine Datenerzeugung |

Die lokale Linkprüfung bestätigte 123 vorhandene Dateiziele und keine defekten Links in der aktuellen Startseite, `docs/`, den neuen Bereichs-READMEs und der Archivübersicht. Die unveränderte historische Startseite ist davon ausgenommen. Das Umzugsmanifest erfasst 2.432 verschobene Dateien beziehungsweise Symlinks; bei den sieben Fachtexten wurden anschließend Navigationshinweise ergänzt. Die SHA-256-Werte sind für den abschließenden Stand festgehalten. Die Dateien in den archivierten Build-Bäumen und die beiden verschobenen Python-Skripte bleiben inhaltlich erhalten.

Beim parallelen Start der beiden Make-Builds erschien einmal `jobserver mkfifo: /tmp/GMfifo3: File exists`; beide Builds endeten erfolgreich. Es gab keine gemeldeten Compilerfehler. Frühere Sicherheits- und Sanitizer-Kampagnen wurden für diese reine Strukturänderung nicht wiederholt; ihre Nachweise bleiben im [Prüfverlauf](auth/history/README.md) und im Archiv erhalten. Das Windows-Skript und die Visual-Studio-Konfiguration wurden auf Linux nicht ausgeführt.

Das Verzeichnis enthält keine zugänglichen Git-Metadaten für Status oder Commits. Es wurde kein Commit erstellt. Das Archiv enthält rund 382 MiB bisheriger Build-Dateien; die Aufräumaktion ordnet diese Daten, statt Speicherplatz durch Löschen freizugeben.
