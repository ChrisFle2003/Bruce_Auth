# Gezielte Prüfung des produktiven BRUCE-Auth-v1-Codes

> Historischer Prüfstand: Befehle und Testzahlen beziehen sich auf den jeweiligen damaligen Lauf. Alte Build-Pfade sind in der [Umzugsliste](../../repository-layout.md) zugeordnet; aktuelle Build-Befehle stehen in der [Bedienungsanleitung](../README.md).


Stand: 1. Dezember 2026. Grundlage: [Prüfbericht](verification.md). Die Prüfung verwendete ausschließlich künstliche Zugangsdaten und isolierte temporäre Speicher. Der Befund trennt beobachtete Fehler, aus dem Code abgeleitete Eigenschaften und bekannte Architekturgrenzen.

## Bestätigter Implementierungsfehler und Korrektur

**Verfügbarkeit bei restriktivem `umask` — behoben.** `openat(..., 0600)` und `mkdirat(..., 0700)` liefern durch die Prozessmaske möglicherweise restriktivere Modi. Vor der Korrektur prüfte `safe_file` bzw. `open_dir` unmittelbar danach auf exakt `0600`/`0700` und wies selbst erzeugte Objekte ab. Ein künstlicher Nutzer mit korrektem Passwort und Faktor konnte bei `umask 0277` nicht erfolgreich einloggen: Der zunächst fehlschlagende Regressionstest meldete `file must be a single-link regular file owned by this user with mode 0600` (Exit 1). Nach der ersten Korrektur erreichte derselbe Test Backup/Restore und meldete `store directory must be owned by this user with mode 0700` (Exit 1). Zusätzlich musste die neue `.lock`-Datei auf `0600` gesetzt werden. Belege: `src/auth/files.hpp:55–83`, `src/auth/files.hpp:123–139`, `src/auth/files.hpp:176–198`; `tests/auth/test_service.cpp:89–108`.

Neue Dateien und Verzeichnisse erhalten nun per `fchmod` auf ihrem bereits geöffneten Descriptor den vorgesehenen Modus; nur eine **neu erzeugte** Lockdatei wird angepasst. Bereits vorhandene Objekte durchlaufen unverändert die Eigentümer-, Typ-, Link- und Modusprüfung. Der Regressionstest bestätigt nach der Korrektur Login, Backup und vollständigen Restore bei `umask 0277`. Dies ist ein Verfügbarkeitsfehler, kein beobachteter Authentifizierungs- oder Vertraulichkeitsbruch. Schon zuvor unvollständig angelegte, nicht aktive Speicher werden nicht automatisch repariert; Restore benötigt weiterhin leere Ziele.

## Öffentliche Datensätze und Offline-Prüfung

Der öffentliche Versionsdatensatz speichert Nutzername, Version, KDF-Parameter, Salt, 32-Byte-Prüfwert und Historienreferenzen (`src/auth/store.cpp:19–33`, `src/auth/store.cpp:103–119`). Er speichert weder Root noch Nutzer-Seed noch den abgeleiteten Pepper. Root und Seed stammen aus `.root` und dem MAC-geschützten geheimen Aktivdatensatz (`src/auth/store.cpp:50–97`). Die Kandidatenberechnung benötigt den Seed für die HMAC-basierte Vektorabbildung und den aus Root abgeleiteten Pepper vor Argon2id (`src/auth/crypto.cpp:107–169`). Daraus folgt unter der Annahme geheimer, zufälliger Schlüssel: Der öffentliche Dump allein bietet **keinen direkten Passwort-/Dateikandidaten-Prüfpfad über die implementierte Pipeline**. Das ist eine Code- und Datenflussbewertung, kein formaler kryptografischer Beweis. Die 16 künstlichen Referenzfälle prüfen Bindung und Implementierungsübereinstimmung; sie beweisen keine allgemeine Sicherheit (`tests/auth/test_reference.py`).

Wenn **beide** Speicher kopiert werden, kann ein Angreifer Kandidaten offline mit denselben Root-/Seed-Werten und Argon2id-Kosten prüfen. Die lokale Dateitrennung allein ist keine HSM-Isolation. Die 1024D-Rotation erhöht nachweislich weder die geheime Entropie noch die bewiesene Widerstandsfähigkeit (`src/auth/crypto.cpp:116–169`; `docs/auth/security.md`).

## Backup, Restore und Historie

`snapshot()` nimmt Root und aktive Nutzerzustände unter der Speichersperre auf und prüft die vollständige erreichbare Vorgängerkette (`src/auth/store.cpp:138–190`). `AuthService::backup` erzeugt einen zufälligen Recovery-Schlüssel, verschlüsselt den Snapshot per Secretbox und schreibt Schlüssel und Archiv exklusiv als getrennte Dateien außerhalb beider Speicher (`src/auth/service.cpp:45–57`; `src/auth/crypto.cpp:171–184`; `src/auth/files.hpp:203–218`). Restore authentifiziert und validiert den gesamten Inhalt vor der Erstellung aktiver Zielzustände; `.ready` aktiviert sie erst zum Schluss (`src/auth/store.cpp:226–335`). Die vorhandenen Abbruch- und Recovery-Tests decken konkrete I/O-Grenzen ab, aber keinen Stromausfall auf fehlerhafter Hardware.

**Manipulierte Historie — beobachtete Verfügbarkeitsgrenze.** Der neue künstliche Test entfernt einen alten, nicht mehr aktiven öffentlichen Vorgänger. `status` und ein weiterer korrekter Login funktionieren weiterhin, weil `load_user` den aktuellen Datensatz validiert; Backup wird beim Gang durch die Historie kontrolliert abgewiesen, bevor ein neuer Recovery-Schlüssel oder ein Archiv erscheint (`tests/auth/test_service.cpp:109–126`; `src/auth/store.cpp:67–97,168–180`; `src/auth/service.cpp:49–56`). Ein fehlender Vorgänger lässt sich ohne intaktes älteres Backup nicht lokal rekonstruieren. Dagegen blockiert ein beschädigter **aktueller** öffentlicher Datensatz den Login absichtlich beim Hash-/Kettenvergleich. Das schützt die Integrität, kann bei Speicherbeschädigung aber Verfügbarkeit kosten (`src/auth/store.cpp:87–94`; `tests/auth/test_cli.py`).

Ein fehlgeschlagener Backup-Schreibvorgang kann einen bereits erzeugten Recovery-Schlüssel ohne nutzbares Archiv zurücklassen; Ausgabedateien werden nicht überschrieben. Ein unterbrochener Restore kann in seinem Ziel unvollständige Dateien hinterlassen, wird aber ohne abschließende `.ready` nicht als aktiver Speicher akzeptiert. Für einen neuen Versuch ist ein anderes leeres Ziel erforderlich. Schlüsselverlust, gemeinsamer Verlust beider Speicher oder ein beschädigter alter Vorgänger sind durch die Korrektur nicht heilbar.

## Ressourcen und verbleibende Grenzen

- Faktordateien sind auf 1 GiB begrenzt; das Hashen geschieht vor der Speichersperre (`src/auth/crypto.cpp:73–105`; `src/auth/cli.cpp:144–146`). Ein großer lokaler Input kostet dennoch I/O und CPU.
- Snapshots sind auf 256 MiB und höchstens eine Million Einträge begrenzt. Die vollständige Historie wächst weiter; bei Erreichen der Grenzen schlägt Backup kontrolliert fehl. Die spätere [Ressourcenprüfung](resource-audit.md) reproduzierte und behob übermäßigen Speicherverbrauch durch unreferenzierte Dateinamen. Das verbleibende Durchlaufen der geheimen Ablage und der aktiven Historie kostet weiterhin linear Zeit (`src/auth/codec.hpp:5`; `src/auth/store.cpp:138–190`).
- Eine globale Mutex und `flock` halten den Speicher auch während der Argon-Prüfung und des Snapshots gesperrt; es gibt keinen Lock-Timeout oder Online-Ratelimiter (`src/auth/files.hpp:175–199`; `src/auth/service.cpp:17–33`). Die spätere [Ressourcenprüfung](resource-audit.md) verkürzte die Sperre beim Backup um externe Verschlüsselung und Ausgabe. Snapshot und Authentifizierung bleiben serialisiert. Prozessabbruch gibt die Sperren normalerweise frei; Power-Loss-Dauerhaftigkeit ist nicht bewiesen.
- Ein gültiger alter geheimer Aktivdatensatz kann mit vorhandener öffentlicher Historie zurückgespielt werden. Ein externer monotoner Vertrauensanker fehlt. Passwort und unveränderte Originaldatei bleiben nach erfolgreichem Login gültig. Dies sind **bekannte Architekturgrenzen**, keine neu entdeckten Umgehungen (`tests/auth/test_cli.py`; `docs/auth/security.md`).
- Lokale Geheimnisse können bei Kompromittierung desselben Betriebssystemkontos oder von Root gelesen werden. Prozessspeicher, Swap und Core-Dumps sind nicht vollständig geschützt. Die Anwendung wird dadurch nicht zu einem HSM (`include/bruce/auth/auth.hpp:11–34`; `docs/auth/security.md`).

## Verifikation nach der Korrektur

Alle Builds verwendeten die lokal bereitgestellten offiziellen Libsodium-Header und die echte Bibliothek 1.0.18. Die bereits abgeschlossenen großen Fuzz-Kampagnen wurden nicht ohne Anlass wiederholt; die vollständige ASan-Suite enthält die vier kleinen Fuzz-Ziele und wurde wegen der geänderten Dateispeicherung erneut ausgeführt.

| Lauf | Befehl | Exit-Code | Ergebnis |
|---|---|---:|---|
| Release | `ctest --test-dir build-auth-official --output-on-failure -j1` | 0 | 11/11 bestanden |
| UBSan | `ctest --test-dir build-auth-official-ubsan --output-on-failure -j1` | 0 | 11/11 bestanden |
| ASan, LeakSanitizer deaktiviert | `ASAN_OPTIONS=detect_leaks=0:halt_on_error=1 ctest --test-dir build-auth-asan --output-on-failure -j1` | 0 | 15/15 bestanden |
| TSan, gemischte Parallelität | `TSAN_OPTIONS=halt_on_error=1 ./build-auth-tsan/test_auth_concurrency` | 0 | 1 Lauf bestanden, keine Meldung |

Logs: `build-auth-official/verification/production-audit-tests.log`, `build-auth-official-ubsan/verification/production-audit-tests.log`, `build-auth-asan/verification/production-audit-tests.log`. LeakSanitizer bleibt wegen der im [Prüfbericht](verification.md) beschriebenen `ptrace`-Umgebungslücke ungeprüft. Ein bestandener Testlauf oder die 1024D-Abbildung sind kein Sicherheitsbeweis.
