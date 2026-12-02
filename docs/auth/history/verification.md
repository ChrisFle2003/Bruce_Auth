# Nachprüfung mit offiziellen Libsodium-Headern

> Historischer Prüfstand: Befehle und Testzahlen beziehen sich auf den jeweiligen damaligen Lauf. Alte Build-Pfade sind in der [Umzugsliste](../../repository-layout.md) zugeordnet; aktuelle Build-Befehle stehen in der [Bedienungsanleitung](../README.md).


Datum: 1. Dezember 2026. Plattform: Linux amd64, GCC 14.2.0, CMake 3.31.6, Python 3.13.5.

## Installation

`sudo -n apt-get install -y --no-install-recommends libsodium-dev` scheiterte mit Exit1 am gesetzten `no new privileges`. Systemrechte und Systemeinstellungen wurden nicht verändert.

Stattdessen wurden die offiziellen Debian-Pakete `libsodium-dev` und `libsodium23`, jeweils Version `1.0.18-1+deb13u1`, mit APT heruntergeladen und ohne Root-Rechte unter `build-auth-deps/` entpackt. Die systemweite Paketdatenbank bleibt unverändert. Die lokale Bereitstellung enthält unveränderte offizielle Header, pkg-config-Metadaten und die passende Bibliothek.

SHA256 des Entwicklungspakets, übereinstimmend mit dem APT-Paketindex:

```text
eb6425199b9ecd4a997a834be40dbef6ccf3974da9fe6b2c07cfed5d56423c40
```

Compiler-Includepfad und Laufzeitverknüpfung wurden geprüft: Beide zeigen auf `build-auth-deps/usr/`. Der frühere Aufbau mit temporären ABI-Deklarationen wurde nicht verwendet.

## Build und vollständige Tests

Vom Repository-Hauptverzeichnis aus gelten für die lokale Paketbereitstellung:

```bash
export PKG_CONFIG_PATH="$PWD/build-auth-deps/usr/lib/x86_64-linux-gnu/pkgconfig"
export PKG_CONFIG_SYSROOT_DIR="$PWD/build-auth-deps"

cmake -S . -B build-auth-official -DBRUCE_BUILD_AUTH=ON -DBUILD_TESTING=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build-auth-official -j 4
ctest --test-dir build-auth-official --output-on-failure

cmake -S . -B build-auth-official-ubsan -DBRUCE_BUILD_AUTH=ON -DBUILD_TESTING=ON -DCMAKE_BUILD_TYPE=Debug '-DCMAKE_CXX_FLAGS=-fsanitize=undefined -fno-sanitize-recover=all'
cmake --build build-auth-official-ubsan -j 4
ctest --test-dir build-auth-official-ubsan --output-on-failure
```

Für die tatsächliche Nachprüfung wurden frische CMake-Caches verwendet und eventuell gesetzte CPATH-/Library-Overrides entfernt. Die Header-/Linkprobe bestand in beiden Konfigurationen.

| Konfiguration | CMake | Build | CTest | Ergebnis | Dauer |
|---|---:|---:|---:|---|---:|
| Release | 0 | 0 | 0 | 8/8 bestanden | 8,94 s |
| Debug + UndefinedBehaviorSanitizer | 0 | 0 | 0 | 8/8 bestanden | 20,51 s |

Keine fehlgeschlagenen oder übersprungenen Tests, keine Compilerwarnungen, keine Sanitizer-Meldungen. Im Debug-Build sind die Assertions des ursprünglichen Core-Tests aktiv. Die neuen Auth-Tests sind auch bei `NDEBUG` aktiv.

Testziele: `core`, `auth_crypto`, `auth_store`, `auth_service`, `auth_codec`, `auth_faults`, `auth_recovery`, `auth_cli`. Das CLI-Ziel enthält 16 Black-Box-Szenarien; die anderen Ziele enthalten zusätzliche Ergebnis-, Speicher-, Recovery- und Fehler-Injektionsprüfungen.

Build-/Konfigurations-/Testlogs liegen unter `build-auth-official/verification/` und `build-auth-official-ubsan/verification/`.

Ein erfolgreicher Testlauf bestätigt die vorhandenen Prüfungen; er ersetzt kein unabhängiges Sicherheitsaudit.

## Erweiterte Sicherheitsprüfung

Die folgenden Ergebnisse ergänzen den historischen Stand von 8/8 Zielen. Alle Zugangsdaten und Speicher waren künstlich und lagen in separaten temporären Verzeichnissen. Die neuen Testziele sind in `CMakeLists.txt` eingebunden; `BRUCE_AUTH_BUILD_FUZZ=ON` schaltet zusätzlich vier deterministische Fuzz-Kampagnen frei.

Nach den oben genannten lokalen Paketvariablen lassen sich die beiden zusätzlichen Sanitizer-Konfigurationen so erstellen:

```bash
cmake -S . -B build-auth-asan -DBRUCE_BUILD_AUTH=ON -DBUILD_TESTING=ON -DBRUCE_AUTH_BUILD_FUZZ=ON -DCMAKE_BUILD_TYPE=Debug '-DCMAKE_CXX_FLAGS=-fsanitize=address,undefined -fno-omit-frame-pointer -fno-sanitize-recover=all'
cmake --build build-auth-asan -j4
ASAN_OPTIONS=detect_leaks=0:halt_on_error=1 ctest --test-dir build-auth-asan --output-on-failure -j1

cmake -S . -B build-auth-tsan -DBRUCE_BUILD_AUTH=ON -DBUILD_TESTING=ON -DCMAKE_BUILD_TYPE=Debug '-DCMAKE_CXX_FLAGS=-fsanitize=thread -fno-omit-frame-pointer -fno-sanitize-recover=all'
cmake --build build-auth-tsan --target test_auth_concurrency -j4
TSAN_OPTIONS=halt_on_error=1 ./build-auth-tsan/test_auth_concurrency
```

| Lauf | Befehl/Testumfang | Exit-Code | Ergebnis |
|---|---|---:|---|
| Release, offizielle Header | `ctest --test-dir build-auth-official --output-on-failure -j1` | 0 | 11/11 bestanden; 0 fehlgeschlagen, 0 übersprungen; 28,60 s |
| Debug + UBSan, offizielle Header | `ctest --test-dir build-auth-official-ubsan --output-on-failure -j1` | 0 | 11/11 bestanden; 0 fehlgeschlagen, 0 übersprungen; 41,63 s |
| Debug + ASan/UBSan, offizielle Header | `ASAN_OPTIONS=detect_leaks=0:halt_on_error=1 ctest --test-dir build-auth-asan --output-on-failure -j1` | 0 | 15/15 bestanden, einschließlich vier Fuzz-Zielen; 0 fehlgeschlagen, 0 übersprungen; 47,32 s |
| Debug + TSan, offizielle Header | `TSAN_OPTIONS=halt_on_error=1 ./build-auth-tsan/test_auth_concurrency` | 0 | Dreimal bestanden; keine Datenrennenmeldung. Je Lauf: 4 Threads, 4 Prozesse, 16 Logins, 18 Registrierungen, 16 Backup/Restores. |
| Bestehender Bruce-Build, Auth deaktiviert | `cmake -S . -B /tmp/bruce-auth-core-security -DBRUCE_BUILD_AUTH=OFF -DBUILD_TESTING=ON -DCMAKE_BUILD_TYPE=Debug`, danach Build und CTest | 0 | 1/1 Core-Test bestanden; bisherige Ziele gebaut |

Der erste ASan-Aufruf mit `ASAN_OPTIONS=detect_leaks=1:halt_on_error=1` schlug mit Exit-Code 8 bei allen damaligen 12 Testzielen fehl: LeakSanitizer meldete bereits beim ursprünglichen Core-Test einen fatalen Umgebungsfehler wegen `ptrace`. Daraus folgt **kein Ergebnis zur Leckfreiheit**. Der anschließende Lauf mit `detect_leaks=0` prüfte Speicherzugriffe, aber keine Lecks. Der TSan-Lauf instrumentierte Bruce Auth und den Parallelitätstest; eine unsanitizierte Libsodium-Bibliothek und Prozesssperren werden damit nicht vollständig analysiert.

Die vier separaten Fuzz-Läufe wurden zusätzlich zu CTest jeweils mit 5.000 Eingaben und Seed `20261201` ausgeführt:

```bash
for mode in codec envelope snapshot records; do
  ASAN_OPTIONS=detect_leaks=0:halt_on_error=1 ./build-auth-asan/fuzz_auth "$mode" 5000 20261201
done
```

| Modus | Akzeptiert | Kontrolliert abgewiesen | Neue Corpus-Eingaben | Ergebnis |
|---|---:|---:|---:|---|
| `codec` | 1.016 | 3.984 | 16 | Exit 0 |
| `envelope` | 157 | 4.843 | 5 | Exit 0 |
| `snapshot` | 168 | 4.832 | 22 | Exit 0 |
| `records` | 208 | 4.792 | 23 | Exit 0 |

`snapshot` und `records` versiegeln die veränderten Klartextdaten erneut mit einem künstlichen gültigen Schlüssel. Dadurch erreichen sie Parser hinter der Secretbox-Prüfung; bloß beschädigte Ciphertexte würden meist vorher abgewiesen. Jeder 32. Fall ist ein erneut geprüfter gültiger Kontrollfall; ein fehlgeschlagener Kontrollfall beendet die Kampagne. Die Kampagnen verwenden GCC `trace-pc` mit einer kleinen In-Memory-Corpus und sind **kein LLVM-libFuzzer-Lauf**. Die gemeldeten Bitmap-Slots sind keine vollständige Codepfadabdeckung. Die Eingaben sind auf kurze Testfälle begrenzt; 5.000 Fälle pro Modus beweisen weder Absturzfreiheit noch eine feste Ressourcenobergrenze für alle gültigen Größen.

Der neue Lebenszyklus-Test injiziert Fehler, Prozessabbruch und Teilwrites in **118 Testszenarien** an **51 verschiedenen** `fsync`-, `write`- und `renameat`-Aufrufpositionen bei Initialisierung, Registrierung, Backup und Restore. Er prüft alte/neue aktive Zustände, die gesondert gemeldete unklare Aktivierung nach dem letzten Sync, Wiederverwendbarkeit des alten Zugangs sowie unvollständige Backups und Restores. Der Parallelitätstest prüft eindeutige Versionen und wiederherstellbare Snapshots unter gemischten Operationen. Die ursprünglichen Login-Commit-Tests bleiben bestehen. Diese Prozessprüfungen simulieren keinen Stromausfall und keine fehlerhafte Dateisystem-Hardware.

Der unabhängige Python-Referenztest verglich **16** künstliche Eingabesätze mit der C++-Pipeline: feste und zufällig erzeugte Fälle sowie Einzelvariationen von Nutzer, Passwort, Dateihash, Nutzer-Seed, Root, Salt und Version. Python berechnete SHA-256, HMAC, Vektorrotation und Serialisierung separat; Argon2id kam in beiden Fällen aus der echten offiziellen Libsodium-Bibliothek 1.0.18. Die künstliche Geheimnissuche prüfte 14 CLI-Ausgabeströme, fünf öffentliche CLI-Dateien, sieben öffentliche API-Dateien und verschlüsselte Backups gegen Passwort, Faktordaten, Fingerprint, Root, Seed, Pepper und Vektor in mehreren Darstellungen. Kein gesuchtes Muster erschien. Das ist eine gezielte Lecksuche, kein Beweis gegen jede Form von Informationsabfluss.

Drei gemessene erfolgreiche Logins benötigten in einem Release-Lauf 153,55 / 158,70 / 154,70 ms. Die öffentliche Historie wuchs von 167 auf 668 Bytes in vier Datensätzen, also um 167 Bytes je Login. Die Verifier-Ableitungen bei identischen Argon2id-Parametern benötigten für HMAC-Baseline 75,06 / 69,85 / 78,96 ms und für 1024D 75,31 / 73,85 / 78,50 ms; Peak-RSS des gesamten Testprozesses: 86.180 KiB. Einzelne, unkontrollierte Messwerte erlauben keine Aussage über einen stabilen Performanceabstand oder einen Sicherheitsgewinn der 1024D-Abbildung.

Die vollständigen CTest-Ausgaben liegen in `build-auth-official/verification/extended-tests.log`, `build-auth-official-ubsan/verification/extended-tests.log`, `build-auth-asan/verification/asan-tests.log`; die korrigierten Fuzz-Zahlen in `build-auth-asan/verification/fuzz-review-fixed.log` und der dreifache TSan-Lauf in `build-auth-tsan/verification/concurrency-tests.log`.

Eine anschließende [gezielte Prüfung des produktiven C++-Codes](production-audit.md) fand und behob einen `umask`-abhängigen Verfügbarkeitsfehler. Ihre neueren vollständigen Testergebnisse und die verbleibenden Grenzen sind dort getrennt dokumentiert.

Die folgende [Ressourcen- und Verfügbarkeitsprüfung](resource-audit.md) reproduzierte und behob zwei Backup-Probleme durch unreferenzierte Dateinamen und unnötig lang gehaltene Sperren. Sie enthält eigene Messwerte, Regressionstests und aktuellere vollständige Suite-Ergebnisse.

Die noch spätere [Altdatei-Wiederherstellungsprüfung](legacy-lock-recovery.md) behandelt Lockdateien mit falschen Rechten, die vor den Lock-Fixes entstanden sind. Dort stehen der zuerst fehlgeschlagene Regressionstest, die begrenzte Reparatur, das manuelle Verfahren und die neueren vollständigen Testergebnisse.
