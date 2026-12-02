# BRUCE Auth v1

[Complete CLI reference in English](../cli.md#authentication-command-reference), including password input, all Auth commands, and exit codes.

Lokales, experimentelles C++20-Addon für Passwort plus exakte Faktordatei. Ein geheimer Nutzerzustand erzeugt eine deterministische 1024D-Integerdarstellung. Nach erfolgreicher Anmeldung werden Zustand, Salt und Prüfwert gemeinsam erneuert. Es gibt kein ML-Training, keine Sessionverwaltung und keine BRX-Dateiverschlüsselung.

## Build

Linux/POSIX, CMake >=3.20, C++20, Threads, pkg-config und **Libsodium >=1.0.18 einschließlich Entwicklungsheadern** werden benötigt. Debian/Ubuntu nennt das Entwicklungspaket `libsodium-dev`. Die Laufzeitbibliothek allein reicht nicht. CMake installiert oder lädt nichts automatisch.

Die bereits lokal vorhandenen offiziellen Libsodium-Dateien liegen unter `local-deps/libsodium/`. In dieser Arbeitskopie vom Repository-Hauptverzeichnis aus:

```bash
cmake --preset auth-local-release
cmake --build --preset auth-local-release -j2
ctest --preset auth-local-release
```

Mit einer systemweiten Libsodium-Entwicklungsinstallation stattdessen das Profil `auth-release` verwenden. Beide Profile legen neue Builds unter `build/` an und installieren nichts. Die früheren Builds samt Logs liegen im [datierten Archiv](../../archive/2026-12-02/README.md); verschobene CMake-Caches nicht wiederverwenden. [Zuordnung der alten Pfade](../repository-layout.md).

Ohne `BRUCE_BUILD_AUTH=ON` wird nur das bisherige Bruce gebaut. Das Addon benötigt weder `--project` noch die vorhandenen, unvollständigen Projektdateien. Auth-Tests verwenden echte Exceptions statt `assert` und bleiben unter `NDEBUG` aktiv. Der alte Core-Test sollte zusätzlich in einem Debug-Build laufen.

Die [erweiterte Sicherheitsprüfung](history/verification.md#erweiterte-sicherheitsprüfung) beschreibt ASan/UBSan, TSan, deterministische Parser-Fuzz-Kampagnen, Lebenszyklus-Abbrüche, Parallelität und einen unabhängigen Krypto-Referenzvergleich. Für die optionalen vier Fuzz-Testziele `-DBRUCE_AUTH_BUILD_FUZZ=ON` setzen; sie benötigen derzeit GCC. In dieser Umgebung war LeakSanitizer wegen `ptrace` nicht lauffähig.

## Lokales Beispiel

Die Programmpfade verwenden das lokale Build-Profil; bei `auth-release` entsprechend `build/auth-release/bruce-auth` einsetzen.

Die folgenden Pfade sind ausschließlich ein lokales Beispiel. Beide Speicher bleiben unter demselben Betriebssystemkonto zugänglich; das ist keine HSM-Isolation.

```bash
BRUCE_AUTH_BASE="$(mktemp -d)"
head -c 32 /dev/urandom > "$BRUCE_AUTH_BASE/factor.bin"
chmod 600 "$BRUCE_AUTH_BASE/factor.bin"

./build/auth-local-release/bruce-auth init --db "$BRUCE_AUTH_BASE/db" --secret-store "$BRUCE_AUTH_BASE/secrets"
./build/auth-local-release/bruce-auth register --db "$BRUCE_AUTH_BASE/db" --secret-store "$BRUCE_AUTH_BASE/secrets" --user Alice --factor-file "$BRUCE_AUTH_BASE/factor.bin"
./build/auth-local-release/bruce-auth login --db "$BRUCE_AUTH_BASE/db" --secret-store "$BRUCE_AUTH_BASE/secrets" --user Alice --factor-file "$BRUCE_AUTH_BASE/factor.bin"
./build/auth-local-release/bruce-auth status --db "$BRUCE_AUTH_BASE/db" --secret-store "$BRUCE_AUTH_BASE/secrets" --user Alice

./build/auth-local-release/bruce-auth backup --db "$BRUCE_AUTH_BASE/db" --secret-store "$BRUCE_AUTH_BASE/secrets" --out "$BRUCE_AUTH_BASE/snapshot.bin" --recovery-key-out "$BRUCE_AUTH_BASE/recovery.key"
./build/auth-local-release/bruce-auth restore --db "$BRUCE_AUTH_BASE/restored-db" --secret-store "$BRUCE_AUTH_BASE/restored-secrets" --in "$BRUCE_AUTH_BASE/snapshot.bin" --recovery-key-file "$BRUCE_AUTH_BASE/recovery.key"
```

Passwörter werden verdeckt am Terminal gelesen. Für Automatisierung akzeptiert `--password-fd N` die **exakten Bytes bis EOF**, einschließlich NUL und Zeilenumbrüchen. Der Aufrufer muss den Descriptor schließen. Keine Passwortargumente oder Passwort-Umgebungsvariablen verwenden. Der Terminalmodus entfernt nur den abschließenden Zeilenumbruch der Eingabe.

Dateien müssen bytegenau erhalten bleiben: neues Speichern, EXIF-Änderungen oder Kompression eines Fotos ändern den Faktor. Nutzername ist case-sensitive; erlaubt sind 1–64 ASCII-Buchstaben, Ziffern, `_` und `-`. Passwortlänge: 1–1024 Bytes. Die technische Mindestlänge ist keine Passwortstärkeempfehlung. Faktordateien dürfen regulär und bis 1 GiB groß sein; leere/öffentliche Dateien bringen keine zusätzliche geheime Entropie.

## Rückgabecodes

| Code | Bedeutung |
|---|---|
| 0 | Operation erfolgreich; Loginzustand dauerhaft fortgeschrieben |
| 1 | Eingabe-, Integritäts-, Datei- oder sonstiger Betriebsfehler |
| 2 | Login abgelehnt; Authentifizierungszustand unverändert |
| 3 | Atomare Aktivierung erfolgt, Dauerhaftigkeit aber unklar; Speicher neu öffnen und Status prüfen |

Es gibt keinen Rückfall auf alte Loginversionen. Nach einem Prozessabbruch unmittelbar vor der Erfolgsausgabe kann die neue Version bereits aktiv sein; dieselben korrekten Zugangsdaten funktionieren weiterhin.

## Speicher und Betrieb

- Beide Wurzeln müssen explizit angegeben werden; sie dürfen nicht überlappen. Elternverzeichnisse müssen existieren. Neue Wurzeln erhalten `0700`; vorhandene Wurzeln müssen dem Prozessnutzer gehören und genau `0700` haben.
- Speicherdateien und Backups müssen regulär, einfach verlinkt, im Eigentum des Prozessnutzers und mit `0600` geschützt sein. Symlinks in Speicherpfaden werden abgewiesen. Elternverzeichnisse nicht von unberechtigten Nutzern verwalten lassen.
- `.root` enthält den geheimen Wurzelschlüssel. `u-…` enthält den aktuellen geheimen Nutzerzustand. `r-…` sind öffentliche Prüfdatensätze; `.pair` verbindet die Speicher. `.ready` aktiviert einen vollständig geschriebenen Speicher.
- `init` und `restore` überschreiben keine vorhandenen Inhalte. `.lock` darf als leeres Sperr-Artefakt vorhanden sein. Nach unterbrochener Initialisierung/Restore einen anderen leeren Zielort verwenden; keine Ready-Marker von Hand erzeugen.
- Kurze Zugriffe werden durch die globale Store-Sperre koordiniert; KDF-Berechnungen und Teile der Snapshot-Aufnahme laufen außerhalb davon. Zwei kooperative KDF-Slots begrenzen gleichzeitig laufende Berechnungen. Sperren haben keinen Timeout. Ein hängender autorisierter Prozess kann andere Operationen blockieren. Es wird ein lokales Dateisystem mit funktionierendem `flock`, atomarem `rename` und Datei-/Verzeichnis-`fsync` vorausgesetzt; keine NFS-/Netzlaufwerkgarantie.
- Historie wächst pro erfolgreichem Login. Backups enthalten nur authentifizierte, erreichbare Historie; unreferenzierte vorbereitete Datensätze sind inert. Automatische Historienbereinigung ist nicht implementiert.

## Wiederherstellung

Ein Backup enthält beide Speicher einschließlich Wurzelschlüssel, aber **weder Passwort noch Faktordatei**. Restore benötigt weiterhin die ursprünglichen Zugangsdaten. Es ist kein Passwort-Reset.

Der zufällige 32-Byte-Wiederherstellungsschlüssel wird ausschließlich in eine neue Datei außerhalb beider Wurzeln geschrieben. Schlüssel und Backup getrennt und möglichst außerhalb desselben Systems aufbewahren. Sie werden nicht überschrieben; nach einem fehlgeschlagenen Export können unvollständige Ausgaben oder eine bereits geschriebene Schlüsseldatei verbleiben. Ein neuer Versuch benötigt neue Ausgabepfade.

Der unverschlüsselte Snapshot ist auf 256 MiB begrenzt, die verschlüsselte Datei auf 256 MiB + 48 Bytes. Für Snapshot, Verschlüsselung, Entschlüsselung und Validierung werden mehrere Speicherpuffer benötigt; das ist **keine** 256-MiB-Gesamt-RAM-Grenze. Große Speicher benötigen entsprechend mehr RAM.

## Bibliothek

`bruce/auth/auth.hpp` bietet `AuthService` mit `register_user`, `authenticate_and_advance`, `status`, `backup` und `LocalSecretStore::restore`. `SecretStore`/`StoreTransaction` erlauben andere Backends. `CommitUnclear` muss separat behandelt werden; eine betroffene Transaktion sperrt weitere Zugriffe bis zur Neueröffnung.

Das Backend liefert aktuell Schlüsselmaterial an den Prozess. Ein echtes HSM mit nicht exportierbaren Schlüsseln benötigt zusätzlich eine Schnittstelle für geschützte Schlüsseloperationen; ein anderer Verzeichnispfad allein genügt nicht. Aufrufer sind für ihre eigenen Passwort-/Digestkopien verantwortlich.

Details: [Protokoll](protocol.md), [Sicherheitsbewertung und Messungen](security.md).

## Prüfverlauf

[Historische Prüfberichte](history/README.md) dokumentieren die jeweiligen Tests und Fehlerkorrekturen. Die [Altdatei-Wiederherstellung](history/legacy-lock-recovery.md) enthält auch das manuelle Verfahren für absichtlich abgewiesene Lockdateien. [Vorbereitung der offenen Stromausfallprüfung](power-loss-preparation.md).
