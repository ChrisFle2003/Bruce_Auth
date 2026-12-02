# BRUCE v4 und BRUCE Auth v1

C++20-Projekt mit einem deterministischen Zahlenkern, einer projektbasierten CLI und dem optionalen experimentellen Auth-Addon. Aktueller Code liegt unter `src/` und `include/`, Tests unter `tests/`. Historische Builds und Prüfberichte sind getrennt eingeordnet.

[Complete CLI reference in English](docs/cli.md): project commands, routing, generation, authentication, backup/restore, and scripting.

## Orientierung: aktuell und historisch

| Bereich | Inhalt | Status |
|---|---|---|
| `src/`, `include/` | Core, JSON-I/O, CLI und Auth | Aktueller Quellcode |
| `tests/`, `bench/` | Tests und C++-Messprogramme | Aktuelle Prüfwerkzeuge |
| `tools/` | Lexikon-Generator und Windows-Benchmarkskript | Unterstützende Skripte |
| `io/schema/` | JSON-Schemas verschiedener Formate | Referenz; Versionsnummer allein bedeutet nicht veraltet |
| `project/` | Korrigiertes Lexikon und erzeugte 1024D-Projektdateien | Mit Bruce geladen und geprüft, siehe [Hinweise](project/README.md) |
| `docs/auth/` | Bedienung, Protokoll, Sicherheitsgrenzen und offene Prüfvorbereitung | Fachliche Dokumentation |
| `docs/auth/history/` | Datierte Prüfberichte und Implementierungsverlauf | Historische Nachweise, keine aktuelle Gesamtfreigabe |
| `archive/2026-12-02/` | Bisherige Builds, Logs und frühere Startseite | Erhaltener Altbestand |
| `build/` | Neu konfigurierte Builds | Lokal erzeugt, nicht Quellcode |
| `local-deps/` | Lokal bereitgestellte offizielle Libsodium-Dateien | Lokale Build-Abhängigkeit |

Die [Repository-Übersicht](docs/repository-layout.md) enthält den Baum und die Zuordnung alter zu neuer Pfade. [Dokumentationsindex](docs/README.md).

## Core bauen und testen

CMake ab 3.20 und ein C++20-Compiler sind erforderlich. Alle Befehle vom Repository-Hauptverzeichnis aus ausführen.

```bash
cmake --preset core-debug
cmake --build --preset core-debug -j2
ctest --preset core-debug
```

Das Debug-Profil lässt die `assert`-Prüfungen des ursprünglichen Core-Tests aktiv. Mit Python 3 wird außerdem der Generator samt echtem C++-Ladevorgang getestet. Die mitgelieferte Projektmappe ist bereits erzeugt:

```bash
./build/core-debug/brucev4 --project project validate
./build/core-debug/brucev4 --project project info
```

Erwartet: `OK`, 1024 Achsen, 16 Zustände und zwei Regeln. [Korrektur und Prüfbericht](docs/project-generation.md). Auch [`mix`, `distance`, `allowed` und `dump`](docs/project-commands.md) sind über mehrere neue Ladevorgänge geprüft.

## Auth bauen und testen

Linux/POSIX, pkg-config, Threads und Libsodium ab 1.0.18 einschließlich Entwicklungsheadern sind erforderlich. Mit einer systemweiten Entwicklungsinstallation:

```bash
cmake --preset auth-release
cmake --build --preset auth-release -j2
ctest --preset auth-release
./build/auth-release/bruce-auth --help
```

Für die **in dieser Arbeitskopie bereits lokal vorhandenen** offiziellen Libsodium-Dateien:

```bash
cmake --preset auth-local-release
cmake --build --preset auth-local-release -j2
ctest --preset auth-local-release
./build/auth-local-release/bruce-auth --help
```

Die Profile installieren oder laden keine Pakete. [Bedienung, Protokoll und Sicherheitsgrenzen](docs/auth/README.md). Die 1024D-Abbildung bleibt experimentell; es wird kein Sicherheitsgewinn gegenüber HMAC/Argon2id und keine bewiesene Quantenresistenz behauptet.

## Hilfsskripte

```bash
python3 -B tools/generate_lexicon_vectors.py --project project
```

Dieser Aufruf schreibt keine Projektdateien. Die frühere doppelte `5` ist korrigiert: Zustands-ID 9 gehört zu `3`, ID 11 weiterhin zu `5`. Erst `--apply` schreibt validierte Projektdateien und legt Sicherungen an. Der Generator erzeugt reproduzierbare Pseudozufallskoordinaten, keine semantisch trainierten Embeddings. Weitere Hinweise unter [tools/](tools/README.md).
