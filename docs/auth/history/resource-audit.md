# Ressourcen- und Verfügbarkeitsprüfung von BRUCE Auth v1

> Historischer Prüfstand: Befehle und Testzahlen beziehen sich auf den jeweiligen damaligen Lauf. Alte Build-Pfade sind in der [Umzugsliste](../../repository-layout.md) zugeordnet; aktuelle Build-Befehle stehen in der [Bedienungsanleitung](../README.md).


Stand: 1. Dezember 2026. Fortsetzung von [production-audit.md](production-audit.md) und [verification.md](verification.md). Alle Versuche verwendeten künstliche Nutzer und temporäre Verzeichnisse; keine vorhandenen Zugangsdaten oder Speicher wurden verändert. Die Zahlen sind Einzelmessungen auf dieser Umgebung, keine garantierten Laufzeitgrenzen.

## Bestätigte Implementierungsfehler

### Unreferenzierte Dateien verbrauchten Backup-Speicher

Vor der Korrektur las und sortierte `Transaction::snapshot()` **alle** Namen im öffentlichen Verzeichnis, obwohl das Backup nur die über den MAC-geschützten Aktivdatensatz erreichbaren öffentlichen Versionsdatensätze benötigt. Auch das geheime Verzeichnis wurde vollständig in eine Namensliste übernommen, einschließlich wirkungsloser `.tmp-*`-Dateien (`src/auth/store.cpp:138–155`, frühere Implementierung; `src/auth/files.hpp:152–174`, frühere Implementierung). Der neue [Regressionstest](../../../tests/auth/test_resource.py) legte 100.000 synthetische, unreferenzierte öffentliche Einträge an. Unter einem 16-MiB-Prozesslimit gelang das kleine Baseline-Backup, das Backup mit den Orphans scheiterte zunächst mit Exit 1 (`std::bad_alloc`). Nach der ersten Korrektur reproduzierte derselbe Test den Fehler für 100.000 unreferenzierte geheime Tempdateien.

Jetzt liest das Backup öffentliche Dateien ausschließlich entlang der aktiven, gehashten Vorgängerkette. Es besucht geheime Verzeichnisnamen einzeln und sammelt/sortiert nur aktive `u-*`-Namen; für `empty()` reicht der erste unerlaubte Eintrag. Der Test bestätigt nach der Korrektur ein wiederherstellbares Backup mit genau einem öffentlichen Versionsdatensatz trotz der künstlichen Orphans (`src/auth/store.cpp:138–191`; `src/auth/files.hpp:152–174,200–205`). Öffentliche Fremddateien werden nicht mehr pauschal als Backup-Fehler behandelt und nicht mitgesichert; `.pair`, `.ready` und jede tatsächlich referenzierte Versionskette bleiben validiert (`src/auth/store.cpp:50–97,168–180`). Diese Änderung verschiebt die Prüfung bewusst von sämtlichen Verzeichnisnamen auf den für Authentifizierung und Recovery wirksamen Datenbestand.

| Synthetischer Zustand | Vorher | Nachher |
|---|---:|---:|
| Nur ein aktiver Datensatz, Backup bei 16 MiB | 4,15 ms; Erfolg | 2,84 ms; Erfolg |
| Zusätzlich 100.000 öffentliche Orphans, Backup bei 16 MiB | 42,82 ms; `std::bad_alloc` | 3,31 ms; Erfolg |
| Zusätzlich 100.000 geheime `.tmp-*`-Dateien, Backup bei 16 MiB | Exit 1 nach erster Teilkorrektur | 53,47 ms; Erfolg |

Ohne das Speicherlimit stieg das alte Backup mit 0/10.000/30.000 öffentlichen Orphans in einem Lauf von 2,17 auf 11,00 und 17,78 ms. Mit 250.000 öffentlichen Orphans scheiterte es unter 24 und 32 MiB, während 64 MiB ausreichten. Die Zeiten enthalten CLI-Start und Dateisystemeinflüsse; sie sind keine Benchmarks mit kontrollierter Streuung. **Vor der nachstehenden Sperrzeit-Korrektur** kosteten 100.000 geheime Tempdateien noch rund 53 ms unter der globalen Sperre. Der Speicherbedarf für eine vollständige Namensliste war bereits entfallen; die Laufzeit blieb linear.

### Langsame externe Backup-I/O hielt die globale Sperre

`AuthService::backup()` hielt die `StoreTransaction` bis zum Ende der Funktion. Damit blieben lokale Mutex und `flock` auch während Secretbox-Verschlüsselung und `fsync` von Recovery-Schlüssel und Backup-Ausgabedatei belegt (`src/auth/service.cpp:45–57`; `src/auth/files.hpp:175–199`). Der neue [Regressionstest](../../../tests/auth/test_backup_lock.cpp) hielt ausschließlich den `fsync` der externen künstlichen Schlüsseldatei an. Vor der Korrektur konnte `status` des unveränderten Kontos währenddessen nicht fertig werden; der Test schlug mit Exit 1 fehl. Nach der Korrektur wird die Transaktion direkt nach dem vollständig validierten, eigenständigen Snapshot zerstört. Der Statusaufruf beendet sich, während die externe I/O noch angehalten ist, und das anschließend fertige Backup lässt sich wiederherstellen (`src/auth/service.cpp:49–57`). Das Snapshot-Ergebnis bleibt ein konsistenter Zeitpunkt; spätere Logins verändern dessen Bytes nicht.

## Lange aktive Historie: Messung vor der Sperrzeit-Korrektur

Der reproduzierbare [synthetische Benchmark](../../../bench/bench_auth_storage.cpp) erzeugt eine echte Alice-Registrierung und schreibt für ein separates künstliches Historienkonto 1, 1.000 und 5.000 Versionen direkt über den Store. Die Historienversionen enthalten keine nutzbaren Zugangsdaten und umgehen für diese Messung bewusst die Argon-Kosten; gemessen werden allein Snapshot, gesperrte Zeit und Snapshotgröße. Eine gleichzeitige `status`-Abfrage für Alice nutzt dieselbe Sperre wie ein Login. `./build-auth-official/bench_auth_storage` lieferte:

| Versionen | Snapshot | Wartezeit `status` | Snapshotgröße |
|---:|---:|---:|---:|
| 1 | 0,11 ms | 0,18 ms | 1.180 Bytes |
| 1.000 | 12,14 ms | 12,29 ms | 243.937 Bytes |
| 5.000 | 70,13 ms | 70,43 ms | 1.215.937 Bytes |

Der Snapshot prüft und serialisiert jede erreichbare Vorgängerversion. Die lineare Zunahme der **Gesamtarbeit** bleibt real; die hier gemessene Sperrwartezeit wurde in der folgenden Nachprüfung gesenkt. Ein willkürliches Abschneiden der Kette wäre kein sicherer Fix.

Weitere Grenzen: maximal 256 MiB Klartext-Snapshot und höchstens eine Million Snapshot-Einträge (`src/auth/codec.hpp`). Auch das speicherschonende Durchlaufen der geheimen Ablage kostet linear Zeit. Ein Prozess mit Schreibzugriff auf die Modus-0700-Speicher unter derselben UID kann damit Verfügbarkeit beeinträchtigen; ein bloßer **Lese-Dump** der öffentlichen Datenbank kann keine Dateien platzieren. Die Lösung führt keine HSM-Isolation, kein Lock-Timeout und keinen bewiesenen Zusatzschutz durch die 1024D-Abbildung ein.

## Verifikation des damaligen Stands

Mit den lokal bereitgestellten offiziellen Libsodium-Headern und der passenden echten Bibliothek 1.0.18:

| Lauf | Befehl | Ergebnis |
|---|---|---|
| Release | `ctest --test-dir build-auth-official --output-on-failure -j1` | 13/13 bestanden, Exit 0 |
| Debug + UBSan | `ctest --test-dir build-auth-official-ubsan --output-on-failure -j1` | 13/13 bestanden, Exit 0 |
| Debug + ASan/UBSan | `ASAN_OPTIONS=detect_leaks=0:halt_on_error=1 ctest --test-dir build-auth-asan --output-on-failure -j1` | 17/17 bestanden, Exit 0; einschließlich vier kurzer Parser-Fuzz-Ziele |
| TSan, betroffene Parallelität | `TSAN_OPTIONS=halt_on_error=1 ./build-auth-tsan/test_auth_concurrency` und `./build-auth-tsan/test_auth_backup_lock` | beide bestanden, Exit 0; keine Datenrennenmeldung |

Die 16-MiB-Speichergrenze im Regressionstest gilt für Release und UBSan. Im ASan-Build läuft derselbe Wiederherstellungsfall ohne diesen virtuellen Adressraumgrenzwert, weil ASan einen großen Shadow-Adressbereich benötigt. Die großen früheren Fuzz-Kampagnen wurden nicht wiederholt; die geänderten Snapshot-/Restore-Pfade liefen durch die vollständige ASan-Suite. LeakSanitizer bleibt wegen der beschriebenen `ptrace`-Umgebungslücke ungeprüft. Logs: `build-auth-official/verification/resource-audit-tests.log`, `build-auth-official-ubsan/verification/resource-audit-tests.log`, `build-auth-asan/verification/resource-audit-tests.log`. Die Tests belegen die geprüften Fälle, keine allgemeine Ressourcenobergrenze und keinen kryptografischen Sicherheitsgewinn der 1024D-Abbildung.

## Nachprüfung: Sperrzeit bei Historie und geheimen Tempdateien

Stand: 1. Dezember 2026. Nur künstliche Konten und neue temporäre Verzeichnisse wurden verwendet; vorhandene Nutzerdaten blieben unberührt. Die folgenden Befunde und Messungen ersetzen die obigen Aussagen zur **Sperrwartezeit**, nicht die historischen Testergebnisse.

### Bestätigte Fehler und Test-vor-Fix-Nachweise

| Befund | Zuerst fehlschlagender Regressionstest | Kleinster sicherer Fix |
|---|---|---|
| Vollständige Vorgängerkette unter globalem `flock` und Prozess-Mutex | [test_snapshot_lock.cpp](../../../tests/auth/test_snapshot_lock.cpp): künstlich angehaltener Vorgänger blockierte parallelen Login über die Zwei-Sekunden-Grenze; Exit 1 | `Transaction::snapshot()` fixiert Root, aktive Datensätze und ihre MAC-geschützten Köpfe unter der Sperre. Danach validiert und serialisiert es die unveränderlichen, hashadressierten öffentlichen Vorgänger ohne globale Sperre ([store.cpp](../../../src/auth/store.cpp)). |
| Geheimer Tempdatei-Scan unter globaler Sperre | [test_temp_scan_lock.cpp](../../../tests/auth/test_temp_scan_lock.cpp): angehaltenes `readdir()` blockierte gültigen Login; Exit 1 | Eigener lokaler Mutex und `.members.lock`-`flock` serialisieren neue Nutzer gegen den Namensscan; existierende Logins dürfen fortfahren ([files.hpp](../../../src/auth/files.hpp), `MemberLock`; [store.cpp](../../../src/auth/store.cpp), `commit`/`snapshot`). |
| Verzeichnisänderung während des freigegebenen Scans konnte eine unvollständige Namensliste liefern | Derselbe Test verlangte einen erneuten Scan nach parallelem Login; zuvor Exit 1: `concurrent directory mutation was not rescanned` | Vor Freigabe der globalen Sperre wird ein Linux-`inotify`-Watch installiert. Nach jedem Scan wird unter der Sperre die Ereignisqueue geprüft. Jede Änderung erzwingt Wiederholung, höchstens acht Versuche. Danach kontrollierte Ablehnung statt möglicherweise unvollständigem Backup (`Transaction::snapshot()`). |
| Unbegrenztes Durchlaufen wirkungsloser Tempnamen | Der künstliche `readdir()`-Wrapper gab 1.000.001 Tempnamen zurück; zuvor Exit 1: `unbounded synthetic temp enumeration was accepted` | Höchstens eine Million geheime Verzeichniseinträge je Versuch; Überschreitung beendet das Backup ohne Recovery-Ausgabe (`Transaction::snapshot()`, `scanned`). |
| Veränderte Fehlermeldung im gleichzeitigen Registrierungsrennen nach Freigabe der globalen Sperre | Bestehender [test_concurrency.cpp](../../../tests/auth/test_concurrency.cpp): Exit 1: `non-monotonic user version` | `commit()` prüft nach Erwerb der Mitgliedschaftssperre erneut und meldet dem unterlegenen Registrierungsversuch wieder `user already exists`. |

Die beiden neuen Tests bestätigen zusätzlich: Ein wiederhergestelltes Backup enthält den konsistenten alten Zustand, während der Live-Login bereits weiter ist; eine später vollendete Registrierung gelangt nicht teilweise in dieses Backup. Ein Prozessabbruch beim Vorgängerlesen oder Temp-Scan hinterlässt keine gestrandete Sperre. Ein manipuliertes Vorgängerdokument wird vor Ausgabe von Backup und Recovery-Schlüssel abgewiesen. Die Kette wird weder gekürzt noch ungeprüft übernommen. Diese Aussagen gelten für kooperierende Store-Operationen und die getesteten Abbruchpunkte; kein Stromausfall wurde simuliert.

### Vorher/Nachher-Messung

Der [synthetische Benchmark](../../../bench/bench_auth_storage.cpp) verwendet echte Dateisystemeinträge. Bei Tempdateien startet `status` fünf Millisekunden nach Beginn des Snapshots; der erzwungen angehaltene Temp-Scan-Test sichert die tatsächliche Überlappung unabhängig vom Scheduling ab. Einzelmessungen auf dieser Umgebung, keine garantierten Latenzen:

| Fall | Vorher: Snapshot/Scan | Vorher: `status`-Wartezeit | Nachher: Snapshot | Nachher: `status`-Wartezeit |
|---|---:|---:|---:|---:|
| 5.000 aktive Versionen | 70,13 ms | 70,43 ms | 59,38 / 79,24 ms | 0,14 / 0,09 ms |
| 100.000 geheime Tempdateien | 53,47 ms | Scan hielt die Sperre rund 53 ms; keine getrennte Messung | 39,77 / 50,52 ms | 1,10 / 2,14 ms |

Die beiden Nachher-Werte stammen aus separaten Läufen nach allen Codeänderungen und zeigen die Schwankung durch Dateisystem und Scheduling. Beim deterministisch angehaltenen Scan schloss ein gültiger Login nach 152 ms einschließlich Argon2id ab; zuvor überschritt er die Zwei-Sekunden-Testgrenze. Die Werte zeigen kürzere **Sperrwartezeit**; die lineare Scan- und Historienarbeit bleibt. Ein Login hält die globale Sperre weiterhin während seiner KDF-Arbeit.

### Verbleibende Grenzen und Verifikation

- Ein Backup liest und prüft weiter jede aktive Vorgängerversion. Laufzeit und Snapshotgröße wachsen linear; 256 MiB Klartext und eine Million Snapshot-Einträge bleiben die Formatgrenzen. Der geheime Namensscan ist ebenfalls linear. Neue Registrierungen warten währenddessen auf die Mitgliedschaftssperre. Die Aufnahme und Prüfung aller aktiven Nutzer hält noch die globale Sperre und wächst mit der Nutzerzahl.
- Acht durch parallele Änderungen unbrauchbare Scans oder mehr als eine Million geheime Einträge führen zu einem kontrollierten Backup-Fehler. Ein lokaler Schreiber derselben UID kann die Verfügbarkeit weiter beeinträchtigen; ein bloßer Lese-Dump der öffentlichen Datenbank kann diese Dateien nicht erzeugen. `inotify` ist eine zusätzliche Linux-Abhängigkeit; ohne Watch scheitert das Backup kontrolliert.
- Externes Replay eines alten gültigen geheimen Aktivdatensatzes bleibt ohne monotonen Vertrauensanker möglich. Der lokale Secret Store ist kein HSM. Weder Tests noch Messungen belegen zusätzliche Entropie oder einen kryptografischen Sicherheitsgewinn durch die 1024D-Abbildung.

Die CMake-Header-/Linkprobe mit den lokal bereitgestellten **offiziellen Libsodium-Headern** und Bibliothek 1.0.18 bestand erneut. Die betroffenen Tests sowie die ganze Suite liefen nach den letzten Codeänderungen:

| Lauf | Befehl | Ergebnis |
|---|---|---|
| Release | `ctest --test-dir build-auth-official --output-on-failure -j1` | 15/15 bestanden, Exit 0; keine Fehler oder übersprungenen Tests |
| UBSan | `ctest --test-dir build-auth-official-ubsan --output-on-failure -j1` | 15/15 bestanden, Exit 0; keine Fehler oder übersprungenen Tests |
| ASan/UBSan | `ASAN_OPTIONS=detect_leaks=0:halt_on_error=1 ctest --test-dir build-auth-asan --output-on-failure -j1` | 19/19 bestanden, Exit 0; vier kurze Parser-Fuzz-Ziele eingeschlossen |
| TSan, betroffene Parallelität | `test_auth_concurrency`, `test_auth_snapshot_lock`, `test_auth_temp_scan_lock`, `test_auth_backup_lock` aus `build-auth-tsan/` mit `TSAN_OPTIONS=halt_on_error=1` | Alle vier bestanden, Exit 0; keine Datenrennenmeldung |

Die größeren abgeschlossenen Fuzz-Kampagnen wurden nicht wiederholt. LeakSanitizer blieb wegen des beschriebenen `ptrace`-Umgebungsproblems ausgeschaltet. Die Tests beweisen keine allgemeine Absturzfreiheit, Dateisystem-Dauerhaftigkeit bei Stromausfall oder kryptografische Verbesserung durch die 1024D-Abbildung.

Die anschließende [KDF- und Aktivdatensatz-Sperrzeitprüfung](lock-audit.md) dokumentiert die spätere Entkopplung von Argon2id und der Aufnahme vieler aktiver Nutzer sowie deren eigene Regressionen und Testergebnisse.
