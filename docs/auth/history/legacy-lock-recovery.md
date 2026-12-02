# BRUCE Auth v1: Altdateien der Sperren wiederherstellen

> Historischer Prüfstand: Befehle und Testzahlen beziehen sich auf den jeweiligen damaligen Lauf. Alte Build-Pfade sind in der [Umzugsliste](../../repository-layout.md) zugeordnet; aktuelle Build-Befehle stehen in der [Bedienungsanleitung](../README.md).


Stand: 2. Dezember 2026. Fortsetzung von [stress-audit.md](stress-audit.md). Alle Versuche benutzten künstliche Konten und neue temporäre Stores unter `/tmp`; vorhandene Nutzerdaten wurden nicht verändert.

## Reproduzierter Fehler

Vor den Veröffentlichungs-Fixes konnten Prozessabbrüche bei restriktiver `umask` bereits benannte, leere Lockdateien mit Modus `0000` hinterlassen. Die neueren Fixes verhinderten weitere solche Dateien, reparierten Altbestände aber nicht. Ein künstlicher CLI-Store mit je einer betroffenen Datei ergab vor dieser Änderung:

| Alte Datei (Modus `0000`) | `status` | Login | Registrierung | Backup | Recovery-Ausgabe beim gescheiterten Backup |
|---|---:|---:|---:|---:|---|
| `.kdf-0` | 0 | 1 | 1 | 0 | Backup und Schlüssel vorhanden |
| `.kdf-1` | 0 | 1 | 1 | 0 | Backup und Schlüssel vorhanden |
| `.members.lock` | 0 | 0 | 1 | 1 | Weder Backup noch Schlüssel vorhanden |

Zahlen sind CLI-Exit-Codes. Die `.kdf`-Dateien werden bei Login und Registrierung in `compute_slot()` geöffnet; Backup benötigt sie nicht. Die Mitgliedschaftssperre wird bei Registrierung und Snapshot benötigt ([store.cpp](../../../src/auth/store.cpp), `compute_slot()`, `Transaction::commit()` und `Transaction::snapshot()`; [files.hpp](../../../src/auth/files.hpp), `MemberLock`). Die zwei positiven [CLI-Regressionstests](../../../tests/auth/test_cli.py) scheiterten **vor** dem Fix mit `cannot open computation slot` und `cannot open membership lock`; die Negativtests blieben grün.

## Begrenzte automatische Reparatur

`open_legacy_lock()` in [files.hpp](../../../src/auth/files.hpp) wird ausschließlich für die drei genannten, leeren Lockdateien benutzt. Es öffnet den Eintrag relativ zum bereits geprüften Store-Verzeichnis mit `O_PATH|O_NOFOLLOW`, prüft am gehaltenen Inode regulären Dateityp, aktuelle UID, genau einen Link, Größe null und einen Modus, dessen Bits eine Teilmenge von `0600` sind. Nur `0000`, `0200` und `0400` können deshalb zu `0600` ergänzt werden. Dateien mit Gruppen-/Fremdrechten, Sonderbits, Inhalt, falschem Eigentümer, mehreren Links oder anderem Typ werden nicht verändert.

Die Rechteänderung erfolgt über `fchmodat2` mit `AT_EMPTY_PATH` auf dem gehaltenen Inode. Danach werden Metadaten erneut geprüft; der Name wird mit `O_NOFOLLOW` geöffnet und Geräte-/Inode-Nummer mit dem ursprünglichen Deskriptor verglichen. Nach einer Reparatur wird die Datei synchronisiert. Fehlt die Linux-Unterstützung für diese inodegebundene Operation oder schlägt die Dauerhaftigkeitsbestätigung fehl, folgt eine kontrollierte Fehlermeldung mit Verweis auf manuelle Wiederherstellung. Es gibt keinen unsicheren `chmod`-Fallback über den Pfad ([files.hpp](../../../src/auth/files.hpp), `open_legacy_lock()`; [store.cpp](../../../src/auth/store.cpp), `compute_slot()`).

Der [Race-Test](../../../tests/auth/test_legacy_lock_race.cpp) ersetzte den Namen zwischen Prüfung und `fchmodat2` durch einen Symlink auf eine künstliche Fremddatei. Geändert wurde nur der gehaltene alte Inode; der Symlink wurde beim erneuten Öffnen abgewiesen, die Fremddatei blieb bei `0000`, die Version bei 1. Nach Rücksetzen des künstlichen Namens gelang ein Login zu Version 2. Die [CLI-Tests](../../../tests/auth/test_cli.py) decken Reparatur von `0000`, `0200` und `0400` sowie Ablehnung von Symlink, Hardlink, Modus `0644`, Verzeichnis und FIFO ab. Für `.members.lock` prüfen sie außerdem, dass nach Ablehnung kein Backup- oder Schlüsselartefakt entsteht. Fremde Eigentümerschaft wurde mangels privilegierter Test-UID nicht dynamisch simuliert; der produktive `st_uid`-Check ist vorhanden.

## Manuelles Verfahren für absichtlich abgewiesene Fälle

1. Alle BRUCE-Auth-Prozesse, die **diesen** Store verwenden, beenden. Ohne diese Voraussetzung darf eine Lockdatei nicht ausgetauscht werden: Ein Prozess könnte noch einen alten Inode gesperrt halten.
2. Beide Store-Verzeichnisse und ihre Berechtigungen prüfen; einen geschützten Offline-Snapshot beider Verzeichnisse anfertigen. Die Kopie enthält Geheimnisse und muss ausschließlich für den Store-Eigentümer lesbar sein.
3. Für genau `.kdf-0`, `.kdf-1` und `.members.lock` mit `stat` ohne Dereferenzierung Dateityp, UID, Linkzahl, Modus und Größe prüfen. Bei einem Symlink zusätzlich dessen Ziel **nicht** automatisch ändern. Unerwartete Eigentümer, Hardlinks oder Inhalte als mögliche Manipulation untersuchen.
4. Nach geklärter Ursache nur die betroffenen Lockdateien in ein privates Quarantäneverzeichnis außerhalb beider Store-Wurzeln verschieben. Nicht die `.lock`-, `.root`-, `.ready`-, `u-*`- oder `r-*`-Dateien entfernen. Die Lockdateien enthalten nach Vertrag keine Nutzerdaten; ihre Namen werden beim nächsten benötigten Vorgang geschützt neu erzeugt. Wenn die Ursache nicht geklärt ist, den Store nicht weiter benutzen und fachliche Hilfe einholen.
5. Zuerst `status` eines künstlichen beziehungsweise bekannten Kontos prüfen, dann mit den eigenen Zugangsdaten einen Login und ein neues Backup ausführen. Backup mit dem Wiederherstellungsschlüssel in einen **neuen, leeren** Teststore restaurieren und dort den erwarteten Versionsstand prüfen. Die Quarantäne erst nach dieser Prüfung gemäß eigener Aufbewahrungsregel behandeln.

Ein aktiver Angreifer mit Schreibrechten unter derselben UID kann auch während der Prüfung Namen oder Inodes austauschen. Die Prüfungen verhindern insbesondere eine Rechteänderung über einen eingesetzten Symlink; sie ersetzen keine Isolation gegen kompromittierte Prozesse derselben UID. Das Replay eines gültigen alten Aktivdatensatzes und fehlende HSM-Isolation bleiben Architekturgrenzen. Die 1024D-Abbildung begründet keinen nachgewiesenen Sicherheitsgewinn.

## Verifikation

Offizielle lokale Libsodium-Header und Bibliothek 1.0.18: CMake konfigurierte mit `PKG_CONFIG_LIBDIR="$PWD/build-auth-deps/usr/lib/x86_64-linux-gnu/pkgconfig" PKG_CONFIG_SYSROOT_DIR="$PWD/build-auth-deps"` erfolgreich (`BRUCE_AUTH_SODIUM_USABLE - Success`). Es erfolgte keine Installation und kein Download.

| Befehl | Exit-Code | Ergebnis |
|---|---:|---|
| `python3 -B tests/auth/test_cli.py build-auth-official/bruce-auth -k legacy` vor dem Fix | 1 | 2/3 Testfälle fehlgeschlagen: Altdateien blockierten Login bzw. Registrierung |
| derselbe gezielte Befehl nach dem Fix und erweiterten Negativtests | 0 | 4/4 Testfälle bestanden |
| Gezielter CTest-Lauf (Befehl unten) | 0 | 6/6 Testziele bestanden |
| `ctest --test-dir build-auth-official --output-on-failure -j1` | 0 | 20/20 Testziele bestanden, 0 fehlgeschlagen, 0 übersprungen; 34,34 s im letzten Lauf |
| `ctest --test-dir build-auth-official-ubsan --output-on-failure -j1` | 0 | 20/20 Testziele bestanden, 0 fehlgeschlagen, 0 übersprungen; 47,03 s im letzten Lauf |

```bash
ctest --test-dir build-auth-official --output-on-failure -R 'auth_(cli|legacy_lock_race|slot_crash|member_lock_crash|backup_lock|kdf_lock)$' -j1
```

Abgeschlossene Fuzz- und Langzeitkampagnen wurden nicht wiederholt, weil Codec, Snapshot-Format und kryptografische Pipeline unverändert blieben. Die Tests simulieren keinen Stromausfall, keine fremde UID und keinen aktiven Angreifer derselben UID über alle möglichen Interleavings.

Die [Vorbereitung der Stromausfallprüfung](../power-loss-preparation.md) erfasst die Dauerhaftigkeitsgrenzen und den derzeit fehlenden Zugang zu einer isolierten Test-VM. Sie enthält ausdrücklich keine Stromausfall-Ergebnisse.
