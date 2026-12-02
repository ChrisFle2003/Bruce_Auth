# BRUCE Auth v1: Vorbereitung der Stromausfallprüfung

Stand: 2. Dezember 2026. **Status: kein Stromausfalltest ausgeführt.** Diese Datei trennt die aus dem Code abgeleiteten Prüfpunkte von beobachteten Ergebnissen. Ausgangspunkte sind [legacy-lock-recovery.md](history/legacy-lock-recovery.md), [stress-audit.md](history/stress-audit.md) und [verification.md](history/verification.md).

## Verfügbarkeit einer isolierten VM

Die lokale Inventarisierung fand `docker`, aber weder `qemu-system-x86_64`, `virsh`, `VBoxManage`, `multipass` noch ein zugängliches `/dev/kvm`. `docker context ls` zeigte ausschließlich `default` mit `unix:///var/run/docker.sock`; ein `desktop-linux`-Kontext fehlt. `docker info` endete mit `permission denied` am Socket. `systemd-detect-virt` meldete `container-other`. Es ist somit **keine ausdrücklich für harte Stromunterbrechung isolierte VM in dieser Umgebung verfügbar oder zugänglich**. Auf die einmalige Rückfrage wurde „verwende Bitte Docker+“ geantwortet. Ein Docker-Container allein würde nur einen Prozessabbruch auf dem Dateisystem seines Hosts liefern; das wäre kein Stromausfalltest. Auch Docker Desktop für Linux nutzt zwar eine VM, aber eine solche VM ist hier nicht als eigener Kontext vorhanden ([Docker-Dokumentation](https://docs.docker.com/desktop/setup/install/linux/)). Es wurden weder Container gestartet noch Prozesse oder Hostsysteme unterbrochen.

## Vorgesehener Versuchsaufbau, sobald eine freigegebene VM verfügbar ist

- Ausschließlich eine ausdrücklich für diesen Versuch freigegebene, wegwerfbare VM und ein eigenes virtuelles Testlaufwerk verwenden. Keine Host-Verzeichnisse oder Nutzerdaten in die VM einbinden. VM-Image und Artefakte nur in einem freigegebenen temporären Bereich anlegen.
- Betriebssystem, Kernel, Hypervisor, Dateisystem, Mount-Optionen und virtuelles Speichergerät vor jedem Lauf protokollieren. Für jeden Versuch von einem definierten VM-Basissnapshot mit künstlichem Konto, künstlicher Faktordatei und bekannten Zugangsdaten starten.
- Ein Gast-Testprogramm meldet dem Host-Controller den erreichten I/O-Punkt über einen vom Testlaufwerk getrennten Kanal. Der Host-Controller beendet **nur diese VM** hart, ohne Gast-`sync` oder reguläres Herunterfahren. Die Meldung beweist nicht, dass die Abschaltung exakt vor einer möglichen Hintergrundschreibung erfolgt; daher jeden Punkt wiederholen und nur die nach Neustart beobachteten Zustände bewerten.
- Nach jedem Neustart ohne Reparaturversuch zuerst Store-Paarung und `status` prüfen. Danach Zugang mit künstlichen Daten testen, Version und Historie verifizieren und gegebenenfalls Backup in einen neuen, leeren Zielstore restaurieren. Bei einem Fehler alle Dateien des Versuches sichern, ohne sie als produktive Nutzerdaten zu behandeln.

## Prüfpunkte und Akzeptanzkriterien

| Vorgang | Relevante Grenzen im Code | Nach Neustart zu prüfen |
|---|---|---|
| Initialisierung | `.root` und `.pair` schreiben; beide Verzeichnisse synchronisieren; `.ready` erst öffentlich, dann geheim aktivieren ([store.cpp](../../src/auth/store.cpp), `initialize()`) | Entweder vollständiger Store oder kontrolliert nicht nutzbarer unvollständiger Store; kein teilweise aktiver Store. |
| Registrierung und Login | Öffentlichen Versionsdatensatz schreiben und DB-Verzeichnis synchronisieren, dann geheimen Aktivdatensatz schreiben, umbenennen und Secret-Verzeichnis synchronisieren ([store.cpp](../../src/auth/store.cpp), `Transaction::commit()`; [files.hpp](../../src/auth/files.hpp), `replace_active()`) | Alte oder neue Version, niemals fehlender Vorgänger oder ausgesperrter bestehender Nutzer. Nach bestätigtem Commit muss die neue Version bestehen. Unreferenzierte öffentliche Datensätze dürfen die alte Version nicht stören. |
| Alte Lockdateien | `fchmodat2` auf gehaltenem Inode, erneute Prüfung, Öffnen desselben Inodes und Datei-`fsync` ([files.hpp](../../src/auth/files.hpp), `open_legacy_lock()`) | `0000`/`0200`/`0400` darf erneut sicher reparierbar sein; `0600` bleibt nutzbar. Andere Typen und Rechte müssen kontrolliert abgewiesen werden. |
| Neue `.kdf-*`- und `.members.lock`-Dateien | Geschützte Tempdatei schreiben und synchronisieren, dann Namen veröffentlichen ([store.cpp](../../src/auth/store.cpp), `compute_slot()`; [files.hpp](../../src/auth/files.hpp), `prepare_member_lock()`) | Fehlende Namen werden sicher neu angelegt; vorhandene Namen sind nutzbar. Temp-Orphans sind wirkungslos. |
| Backup | Konsistenten Snapshot erstellen; Recovery-Schlüssel-Datei und danach Backup-Datei jeweils schreiben und Elternverzeichnis synchronisieren ([service.cpp](../../src/auth/service.cpp), `backup()`; [files.hpp](../../src/auth/files.hpp), `write_external()`) | Fehlt das Backup, bleibt der Quellstore nutzbar. Ist ein Backup vorhanden, muss der vollständige Schlüssel vorhanden sein und ein Restore in einen neuen Store gelingen. Ein einzelner Schlüssel ohne Backup ist als unvollständiger Export zu erkennen. |
| Restore | Alle geprüften Dateien schreiben; beide Verzeichnisse synchronisieren; öffentliche `.ready`, danach geheime `.ready` aktivieren ([store.cpp](../../src/auth/store.cpp), `restore()`) | Ziel ist vollständig wiederhergestellt oder wird kontrolliert als unvollständig abgewiesen. Der Quellstore und das Backup bleiben nutzbar. |

Zusätzlich ist die erstmalige Erstellung von `.lock` mit `O_CREAT|O_EXCL` vor nachträglichem `fchmod` ([files.hpp](../../src/auth/files.hpp), `Lock::acquire()`) als **statische Risikohypothese** zu prüfen. Aus dem Quellcode allein folgt noch kein beobachteter Stromausfallfehler. Ein reproduzierter Implementierungsfehler erhält zuerst einen fehlschlagenden Regressionstest und erst danach den kleinsten sicheren Fix.

## Bisherige Ergebnisse und Grenzen

Es gibt **keine** Messwerte, beobachteten Neustartzustände oder bestätigten neuen Implementierungsfehler aus einem Stromausfalltest. Die früheren Prozessabbruch- und I/O-Fehlerprüfungen in [verification.md](history/verification.md) sind ausdrücklich keine Stromausfallprüfung und wurden hier nicht wiederholt. Produktiver C++-Code, Tests und Nutzerdaten blieben unverändert; eine vollständige Suite wurde mangels Codeänderung nicht erneut ausgeführt.

Ein altes, gültiges Secret-Replay und fehlende HSM-Isolation bleiben Architekturgrenzen. Der Testplan behauptet keinen Sicherheitsgewinn der 1024D-Abbildung.
