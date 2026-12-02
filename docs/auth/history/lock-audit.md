# BRUCE Auth v1: KDF- und Aktivdatensatz-Sperrzeit

> Historischer Prüfstand: Befehle und Testzahlen beziehen sich auf den jeweiligen damaligen Lauf. Alte Build-Pfade sind in der [Umzugsliste](../../repository-layout.md) zugeordnet; aktuelle Build-Befehle stehen in der [Bedienungsanleitung](../README.md).


Stand: 1. Dezember 2026. Fortsetzung der [Ressourcenprüfung](resource-audit.md). Alle Versuche verwendeten künstliche Nutzer in neuen `/tmp`-Verzeichnissen. Vorhandene Nutzerdaten wurden nicht geöffnet oder verändert. Die Zahlen sind Einzelmessungen dieser Umgebung, keine garantierten Latenzen.

## Befunde und zuerst fehlschlagende Tests

| Befund | Reproduktion vor dem Fix | Umsetzung |
|---|---|---|
| Die globale Prozess- und `flock`-Sperre blieb während Argon2id für Prüfung und nächsten Verifier gehalten. `status` und Backup warteten, ebenso ein zweiter Login. | [test_kdf_lock.cpp](../../../tests/auth/test_kdf_lock.cpp) hielt künstlich den ersten `crypto_pwhash`-Aufruf an. `status` oder Backup kamen innerhalb von zwei Sekunden nicht durch; Test Exit 1: `Argon2id held the global lock against status or backup`. | `StoreTransaction::pause_for_compute()` gibt die globale Sperre frei und hält einen von zwei geschützten `.kdf-*`-Slots über einen prozessübergreifenden `flock`. Nach der KDF-Arbeit wird der aktive Zustand unter globaler Sperre erneut gelesen. Nur bei gleicher Version, gleichem Datensatzhash, Kettenwert und Seed wird genau einmal committet. Nach höchstens acht veralteten Prüfungen kommt ein kontrollierter Fehler. Registrierung berechnet ihren Verifier ebenfalls außerhalb der globalen Sperre und prüft beim Commit erneut. Siehe [service.cpp](../../../src/auth/service.cpp), [store.cpp](../../../src/auth/store.cpp), [auth.hpp](../../../include/bruce/auth/auth.hpp). |
| Backup validierte alle aktiven Nutzer unter der globalen Sperre; die Wartezeit wuchs mit der Nutzerzahl. | [test_active_capture_lock.cpp](../../../tests/auth/test_active_capture_lock.cpp) hielt `openat` beim Lesen eines künstlichen Aktivdatensatzes an. `status` konnte vor dem Fix nicht abschließen; Test Exit 1: `active capture held the global lock`. | Die unter der Mitgliedschaftssperre fixierten Nutzernamen werden außerhalb der globalen Sperre gelesen und validiert. Ein vorab installierter Linux-`inotify`-Watch erkennt jede Änderung während der Aufnahme; dann werden die erfassten Bytes verworfen und höchstens sieben weitere Versuche unternommen. Erst eine unter globaler Sperre als unverändert bestätigte Aufnahme wird für den Snapshot verwendet ([store.cpp](../../../src/auth/store.cpp), `Transaction::snapshot`). |
| Die neue Freigabe während Registrierung änderte im Rennen die Fehlermeldung. | Der bestehende [Parallelitätstest](../../../tests/auth/test_concurrency.cpp) scheiterte zunächst mit `non-monotonic user version`. | `commit()` erkennt eine inzwischen vollendete Registrierung auch bei seiner ersten erneuten Prüfung und meldet wieder `user already exists`. |

Der KDF-Test prüft zusätzlich zwei konkurrierende gültige Logins mit jeweils genau einer Versionsfortschreibung, einen ungültigen neben einem gültigen Login ohne Fortschreibung durch den ungültigen, zwei aufeinanderfolgende Zustandsänderungen während einer verzögerten Prüfung, einen per `SIGKILL` abgebrochenen KDF-Prozess und einen während der Prüfung manipulierten Aktivdatensatz. Beim Abbruch bleibt die Version unverändert und der KDF-Slot wird frei; der manipulierte Datensatz wird vor einem Commit abgewiesen. Der Aktivdatensatz-Test lässt zwei Logins während der angehaltenen Backup-Aufnahme abschließen und stellt anschließend die erwartete Version aus dem Backup wieder her. Der bestehende gemischte Thread-/Prozess-Test prüft zusätzlich Registrierung und Backups. Diese Tests decken die genannten Fälle ab, keinen Stromausfall oder alle möglichen Scheduling-Folgen.

## Messwerte

| Szenario | Vorher | Nachher |
|---|---|---|
| Argon2id künstlich angehalten; paralleler `status` und Backup | Beide konnten im Regressionstest innerhalb von 2 s nicht zusammen abschließen. Frühere drei reale erfolgreiche Logins benötigten 153,55 / 158,70 / 154,70 ms, damals unter globaler Sperre ([verification.md](verification.md)). Das ist **keine direkte frühere `status`-Messung**. | `status` und Backup zusammen: 0,62 ms in einem Lauf, 23,02 ms in einem weiteren Lauf, während Argon2id weiterhin angehalten war. Zwei KDF-Slots erlaubten dem zweiten gültigen Login, vor Freigabe des ersten zu enden. |
| Aufnahme aktiver Nutzer künstlich angehalten; paralleler `status` | Vorher nach 2 s noch blockiert (gezielter Regressionstest). | `status` und zwei gültige Logins beendeten sich während der angehaltenen Aufnahme; das wiederhergestellte Backup enthielt beide abgeschlossenen Fortschreibungen. |
| 1.000 künstliche aktive Nutzer mit echten Store-Dateien | Keine direkte frühere Zeitmessung; der alte Code hielt die globale Sperre für die gesamte Aufnahme. | [bench_auth_storage.cpp](../../../bench/bench_auth_storage.cpp): Snapshot 28,93 ms, gleichzeitig gestarteter `status` 0,15 ms. |

Der Benchmark verwendet `StoreTransaction::commit()` mit künstlichen Seeds und ohne nutzbare Passwörter für die 1.000 Konten; er misst Store-Sperrzeit ohne 1.000 Argon2id-Registrierungen. Die absichtlich angehaltenen Tests belegen die Unabhängigkeit vom KDF beziehungsweise vom Aktivdatei-Lesen zuverlässiger als ein zufälliger Timing-Überlapp.

## Verbleibende Grenzen

- Zwei KDF-Slots begrenzen die kooperierende Berechnung auf zwei gleichzeitige Argon2id-Aufrufe pro Store über Threads und Prozesse; jeder verlangt nominell 64 MiB Argon2id-Speicher. Zusätzlicher Prozessspeicher, wartende Anfragen und eine absichtliche lokale Blockade bleiben möglich. `flock` garantiert keine faire Wartefolge und hat hier keinen Timeout.
- Bei acht Änderungen während einer KDF-Prüfung oder Aktivdatensatz-Aufnahme wird kontrolliert abgebrochen. Hohe gleichzeitige Loginrate kann Backups damit wiederholt scheitern lassen, aber keinen gemischten Snapshot veröffentlichen. Die Aufnahme bleibt linear in der Nutzerzahl; das vollständige Lesen der Vorgängerkette und der 256-MiB-Snapshot-Grenzwert bleiben bestehen.
- Manipulation durch einen Prozess mit Schreibzugriff auf den Secret Store unter derselben UID kann Verfügbarkeit beeinträchtigen. Secret-Replay braucht weiterhin einen externen monotonen Vertrauensanker; der lokale Store bietet keine HSM-Isolation. Die 1024D-Abbildung erhält durch diese Sperränderung keinen nachgewiesenen kryptografischen Zusatznutzen.

## Verifikation

Die CMake-Konfigurationen verwenden die lokal bereitgestellten offiziellen Libsodium-Header und die passende Bibliothek 1.0.18; die Header-/Linkprobe bestand. Nach den Codeänderungen wurden die betroffenen Tests und die vollständigen Suites ausgeführt:

| Konfiguration | Befehl | Ergebnis |
|---|---|---|
| Release | `ctest --test-dir build-auth-official --output-on-failure -j1` | 17/17 bestanden, Exit 0 |
| UBSan | `ctest --test-dir build-auth-official-ubsan --output-on-failure -j1` | 17/17 bestanden, Exit 0 |
| ASan/UBSan | `ASAN_OPTIONS=detect_leaks=0:halt_on_error=1 ctest --test-dir build-auth-asan --output-on-failure -j1` | 21/21 bestanden, Exit 0; einschließlich vier kurzer Parser-Fuzz-Ziele |
| TSan, betroffene Parallelität | `test_auth_concurrency`, `test_auth_kdf_lock`, `test_auth_active_capture_lock`, `test_auth_snapshot_lock`, `test_auth_temp_scan_lock` aus `build-auth-tsan/` mit `TSAN_OPTIONS=halt_on_error=1` | Alle fünf bestanden, Exit 0; keine Datenrennenmeldung |

Große frühere Fuzz-Kampagnen wurden nicht wiederholt; die kurze ASan-Suite enthält vier Parser-Kampagnen. LeakSanitizer bleibt wegen der in [verification.md](verification.md) beschriebenen `ptrace`-Umgebungslücke ausgeschaltet. Ein bestandener Testlauf ist kein allgemeiner Sicherheitsnachweis.

Die spätere [Last- und Abbruchprüfung](stress-audit.md) dokumentiert einen behobenen Slot-Veröffentlichungsfehler, gezielte Prozessabbrüche und gemischte Lastmessungen.
