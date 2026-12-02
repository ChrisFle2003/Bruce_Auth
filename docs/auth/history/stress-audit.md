# BRUCE Auth v1: KDF-Slots und optimistische Snapshots unter Last

> Historischer Prüfstand: Befehle und Testzahlen beziehen sich auf den jeweiligen damaligen Lauf. Alte Build-Pfade sind in der [Umzugsliste](../../repository-layout.md) zugeordnet; aktuelle Build-Befehle stehen in der [Bedienungsanleitung](../README.md).


Stand: 1. Dezember 2026. Fortsetzung von [lock-audit.md](lock-audit.md) und [resource-audit.md](resource-audit.md). Sämtliche Versuche verwendeten künstliche Konten und neue `/tmp`-Verzeichnisse; vorhandene Nutzerdaten blieben unberührt. Zeitwerte sind Einzelmessungen dieser Umgebung.

## Bestätigter Implementierungsfehler und Korrektur

[store.cpp](../../../src/auth/store.cpp), `compute_slot()`, legte `.kdf-0` oder `.kdf-1` direkt mit `O_CREAT|O_EXCL` an und setzte erst anschließend mit `fchmod` den Modus `0600`. Bei `umask(0777)` und einem Prozessabbruch unmittelbar nach erfolgreichem `openat` blieb eine Datei mit Modus `0000`. Der nächste Login konnte sie nicht öffnen und der künstliche Nutzer war ausgesperrt. Der **vor der Korrektur ausgeführte** [Regressionstest](../../../tests/auth/test_slot_crash.cpp) endete mit Exit 1: `cannot open computation slot`.

Jetzt hält der Store während der Slot-Erzeugung seine globale Sperre und schreibt zunächst eine eindeutig benannte `.tmp-kdf-*`-Datei. `write_new()` setzt und prüft Modus `0600` und synchronisiert die Datei; erst danach veröffentlicht `renameat` den Slotnamen. Ein Abbruch davor hinterlässt nur eine vom Snapshot ignorierte Tempdatei; ein Abbruch danach einen verwendbaren Slot. Vor dem Warten auf `flock` wird die globale Sperre freigegeben. Die Slotdateien enthalten keine Zugangsdaten und sind nicht Bestandteil des Backups. Ein nach Stromausfall fehlender Slot kann neu angelegt werden; ein Stromausfall wurde hier nicht simuliert ([store.cpp](../../../src/auth/store.cpp), `compute_slot()` und `pause_for_compute()`).

Der anschließend grüne Test tötet künstliche Kindprozesse beim Anlegen, unmittelbar vor dem Sperren und während des Wartens auf zwei belegte Slots. Er injiziert außerdem je einen Öffnungs- und `flock`-Fehler. In allen Fällen bleibt die aktive Version unverändert; der nächste reguläre Login und ein wiederherstellbares Backup funktionieren. Nach dem unterbrochenen Anlegen dauerte der erste erfolgreiche Login in einem Lauf **166,43 ms**. Vorher scheiterte derselbe Login, daher gibt es keine sinnvolle Vorher-Latenz. Der Test mit restriktiver `umask` prüft, dass vor der Rechtekorrektur kein Slotname veröffentlicht wird und der später veröffentlichte Slot verwendbar ist. Es wurde kein echter Nutzerstore verändert.

### Zweiter bestätigter Fehler: Mitgliedschafts-Lock

Der optimistische Snapshot legte `.members.lock` ebenfalls direkt mit `O_CREAT|O_EXCL` an und setzte erst danach die Rechte. Der zuerst ausgeführte [Regressionstest](../../../tests/auth/test_member_lock_crash.cpp) tötete einen künstlichen Backup-Prozess zwischen diesen Schritten bei `umask(0777)`. Ein erneutes Backup scheiterte mit Exit 1: `cannot open membership lock`; der bestehende Login blieb erreichbar, aber die Wiederherstellung war blockiert. Jetzt bereiten `Transaction::snapshot()` und die erstmalige Registrierung unter globaler Sperre eine geschützte `.tmp-member-*`-Datei vor und veröffentlichen `.members.lock` erst danach. Das Warten auf dessen `flock` findet weiterhin ohne globale Sperre statt ([files.hpp](../../../src/auth/files.hpp), `prepare_member_lock()`/`MemberLock`; [store.cpp](../../../src/auth/store.cpp)). Der grüne Test bestätigt einen wiederherstellbaren Backup-Lauf nach dem Abbruch; die Backup-Erstellung dauerte in einem Lauf **0,50 ms**. Vorher scheiterte sie, ein direkter Zeitvergleich ist daher nicht sinnvoll.

## Wiederholte Aktivwechsel und Abbruch

Der erweiterte [Aktivdatensatz-Test](../../../tests/auth/test_active_capture_lock.cpp) stoppt einen künstlichen Backup-Prozess während der aktiven Aufnahme, lässt zwei Logins voranschreiten und beendet den Backup-Prozess. Danach bleibt der Nutzer erreichbar; ein neues Backup lässt sich mit dem korrekten Stand wiederherstellen. In einem zweiten Versuch erzeugt ein Test-Wrapper **32 echte Zustandswechsel** eines separaten künstlichen Kontos während der aktiven Snapshot-Aufnahme. Der Snapshot verwirft seine Versuche und endet mit `active records changed repeatedly during snapshot`, bevor Backup- oder Recovery-Schlüssel-Dateien erscheinen. Ein anschließender Login und ein stabiler Backup/Restore funktionieren. Das bestätigt den geprüften Abbruchpfad, nicht alle denkbaren Prozess- oder Dateisystemfehler.

## Gemischte Last und Messwerte

Der [Last-Benchmark](../../../bench/bench_auth_lock_stress.cpp), ausgeführt mit `./build-auth-official/bench_auth_lock_stress`, startet gleichzeitig zwei gültige und zwei ungültige Login-Worker, Registrierung, wiederholte `status`-Abfragen und Backups. Jedes erfolgreiche Backup wird in einen neuen Zielstore restauriert und seine Version geprüft. Kontrollierte Login-Abbrüche wegen acht veralteter Zustandsprüfungen zählen nicht als erfolgreiche Authentifizierung. Der Endstand muss `1 + erfolgreiche gültige Logins` sein. `status`-Dauer ist eine beobachtete Aufruflatenz einschließlich Dateizugriff und Scheduling und damit nur eine **Obergrenze** für die reine Sperrwartezeit; RSS umfasst den gesamten Prozess.

| Lauf | Gesamtdauer | `status`-Aufrufe / Maximum | Backup-Maximum | Peak-RSS | Ergebnisse |
|---|---:|---:|---:|---:|---|
| 1 | 7.386,06 ms | 6.602 / 3,10 ms | 4,93 ms | 136.228 KiB | 24 gültige Fortschreibungen, 23 ungültige Ablehnungen, 1 kontrollierter veralteter Versuch, 12 Registrierungen, 12/12 wiederherstellbare Backups, Endversion 25 |
| 2 | 6.921,45 ms | 6.244 / 0,53 ms | 23,00 ms | 135.588 KiB | dieselben Ergebniszahlen und Endversion 25 |
| 3, nach beiden Lock-Korrekturen | 6.670,03 ms | 6.023 / 0,58 ms | 19,89 ms | 135.908 KiB | dieselben Ergebniszahlen und Endversion 25 |

Die Läufe 1 und 2 fanden nach dem KDF-Slot-Fix, Lauf 3 zusätzlich nach dem Mitgliedschafts-Fix statt. Für denselben Last-Benchmark existiert kein gemessener Lauf **vor** den beiden Korrekturen; ein Durchsatzgewinn wird daraus nicht behauptet. Der Vorher/Nachher-Nachweis für die behobenen Veröffentlichungsfehler ist der zuerst gescheiterte und danach erfolgreiche Zugang beziehungsweise Backup-Lauf nach dem künstlichen Abbruch. Die früheren, direkt vergleichbaren KDF- und Snapshot-Sperrmessungen stehen in [lock-audit.md](lock-audit.md).

## Verbleibende Grenzen

- Ein gleichzeitiger lokaler Schreiber derselben UID kann Lockdateien oder Secret-Store-Daten manipulieren; die lokale Trennung ist keine HSM-Isolation. Das Replay eines alten gültigen geheimen Aktivdatensatzes bleibt ohne externen monotonen Vertrauensanker möglich.
- Zwei KDF-Slots begrenzen kooperierende Argon2id-Berechnungen, nicht die Zahl wartender Prozesse. Es gibt keinen garantierten fairen `flock`-Zeitplan und keinen Warte-Timeout. Die Tempdatei-Erzeugung kann bei jedem Abbruch einen wirkungslosen Orphan hinterlassen; sehr viele Orphans kosten weiterhin Scanzeit und unterliegen der dokumentierten Eintragsgrenze.
- Die Änderungen verhindern neue ungeschützte Lockdateien bei den getesteten Abbruchpunkten. Die spätere [Prüfung der Altdateien](legacy-lock-recovery.md) reproduzierte die Blockaden und ergänzte eine eng begrenzte automatische Reparatur für leere Lockdateien mit ausschließlich fehlenden Besitzerrechten. Unsichere Typen, Links, Modi und nicht unterstützte Kernel benötigen das dort dokumentierte manuelle Verfahren. Ein Prozess mit vollem Schreibzugriff unter derselben UID bleibt außerhalb der lokalen Schutzgrenze.
- Dauernd wechselnde Aktivdatensätze können Backups kontrolliert scheitern lassen. Ein gescheiterter Snapshot erzeugt kein Recovery-Material; externe Dateischreibfehler **nach** einem erfolgreichen Snapshot folgen dem bestehenden separaten Backup-Fehlerpfad. Die Messungen belegen keinen Sicherheitsgewinn der 1024D-Abbildung.

## Verifikation

Die lokal bereitgestellten offiziellen Libsodium-Header und die passende Bibliothek 1.0.18 wurden bei der CMake-Konfiguration erneut erfolgreich kompiliert und gelinkt. Die abgeschlossenen großen Parser-Fuzz-Kampagnen wurden nicht wiederholt; die kurze ASan-Suite enthält vier Fuzz-Ziele.

| Lauf | Befehl | Ergebnis |
|---|---|---|
| Release | `ctest --test-dir build-auth-official --output-on-failure -j1` | 19/19 bestanden, Exit 0 |
| UBSan | `ctest --test-dir build-auth-official-ubsan --output-on-failure -j1` | 19/19 bestanden, Exit 0 |
| ASan/UBSan | `ASAN_OPTIONS=detect_leaks=0:halt_on_error=1 ctest --test-dir build-auth-asan --output-on-failure -j1` | 23/23 bestanden, Exit 0; einschließlich vier kurzer Parser-Fuzz-Ziele |
| TSan, betroffene Parallelität | `test_auth_concurrency`, `test_auth_slot_crash`, `test_auth_member_lock_crash`, `test_auth_active_capture_lock`, `test_auth_kdf_lock`, `test_auth_temp_scan_lock`, `test_auth_snapshot_lock`, `test_auth_backup_lock` aus `build-auth-tsan/` mit `TSAN_OPTIONS=halt_on_error=1` | Alle acht bestanden, Exit 0; keine Datenrennenmeldung |

LeakSanitizer bleibt wegen der in [verification.md](verification.md) beschriebenen `ptrace`-Umgebungslücke ausgeschaltet. Diese Prüfungen sind kein allgemeiner Sicherheitsnachweis.
