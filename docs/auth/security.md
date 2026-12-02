# Sicherheitsbewertung BRUCE Auth v1

Stand: 1. Dezember 2026. Experimentelle lokale Referenzimplementierung, kein extern auditiertes Authentifizierungssystem. Keine behauptete Quantenresistenz und kein nachgewiesener kryptografischer Zusatznutzen der 1024D-Abbildung.

## Was geschützt werden soll

Ein Angreifer besitzt eine Kopie der **öffentlichen Datenbank**, aber weder den geheimen Wurzelschlüssel noch die Nutzerzustände. Salt, Algorithmus, Vorverarbeitung, Rotation, Quellen und Versionierung gelten als bekannt. Sicherheit darf nicht davon abhängen, dass die Pipeline geheim bleibt.

Der Benutzer besitzt sein Passwort und die exakten Dateibytes. Ein lokaler Betreiber verwahrt Root und Nutzerzustände getrennt von der Datenbank. Die aktuelle Umsetzung speichert diese Geheimnisse als berechtigungsgeschützte lokale Dateien, nicht in einem HSM.

## Warum es funktionieren kann

- Root und Nutzerzustand werden unabhängig aus kryptografischem Zufall erzeugt. Sie bringen echte geheime Entropie ein.
- Ein öffentlicher Datenbank-Dump enthält nicht alles, was zum normalen Nachrechnen eines Passwortkandidaten nötig ist. Die getrennte Schlüsselverarbeitung ist der wesentliche Zusatz zum normalen Passwortprüfwert. NIST beschreibt eine vergleichbare zusätzliche schlüsselgebundene Verarbeitung mit getrennt verwahrtem Schlüssel; das ist keine Zertifizierung dieser Implementierung.
- HMAC bindet Nutzer, Version, vollständigen Fingerprint und 1024D-Darstellung. Eine eventuell später verlustbehaftete Vektorabbildung würde den vollständigen Fingerprint nicht ersetzen.
- Argon2id erhöht Speicher- und Rechenkosten jeder unterstützten Prüfung.
- Ein fehlgeschlagener Login verändert den Nutzerzustand nicht. Erfolgreiche Änderungen werden unter Sperre über einen definierten Commitpunkt aktiviert.
- MAC und Content-Hashes erkennen Manipulationen der aktuellen Datensätze. Backup-Verschlüsselung schützt den gesamten Snapshot einschließlich Geheimnissen, solange der Wiederherstellungsschlüssel geheim bleibt.

Das lässt sich auch mit einer einfacheren geheimnisgebundenen HMAC-Konstruktion erreichen. Weder der größere Vektor noch seine Bitrotation beweisen zusätzliche kryptografische Stärke.

## Schwachstellen und Grenzen

| Bedingung | Auswirkung | Konsequenz/Schutz |
|---|---|---|
| Gleiches Betriebssystemkonto oder Root kompromittiert | Angreifer kann lokale Geheimnisse lesen und Eingaben abfangen | Keine HSM-Isolation; separate Dienstidentität und geschützte Schlüsseloperationen für echten Betrieb entwickeln |
| Root und Nutzerzustand gestohlen | Offline-Prüfung von Passwort-/Dateikandidaten wird möglich | Starke Zugangsdaten, geheime zufällige Faktordatei, Argon-Kosten und Schlüsseltrennung bleiben relevant |
| Passwort und Dateifaktor abgefangen | Die unveränderten Zugangsdaten funktionieren auch nach Zustandswechseln | Die Zustandsfortschreibung verhindert kein Credential-Replay und kein Phishing |
| Gültiger alter Secret-Aktivdatensatz zurückgespielt | Alte Version kann mit vorhandener öffentlicher Historie wieder gültig werden | Lokale MACs verhindern keinen Replay; externer monotoner Vertrauensanker erforderlich |
| Altes Backup wiederhergestellt | Gesamter Speicher und Schlüsselstand werden zurückgesetzt | Restore ist ausdrücklich autorisiert, aber ohne externen Zähler nicht auf Aktualität beweisbar |
| Foto öffentlich/bekannt oder Datei leer | Dateifaktor liefert keine verlässlich zusätzliche geheime Entropie | Für starken Zusatzfaktor mindestens 32 zufällige Bytes verwenden |
| Faktordatei verloren oder verändert | Zugang scheitert auch mit korrektem Passwort | Faktordatei separat sichern; Backup ist kein Passwort-/Faktorreset |
| Speicher verloren und kein konsistentes Backup/Schlüssel | Vorhandene Zugänge nicht rekonstruierbar | Wiederherstellung regelmäßig an leeren Zielorten testen |
| Prozessspeicher, Swap oder Core-Dumps lesbar | Temporäre Geheimnisse können offengelegt werden | Puffer werden nach Möglichkeit gelöscht; kein vollständiger Schutz gegen Dumps, Registerkopien oder Swap; Speicher-/Betriebssystemhärtung ergänzen |
| Bösartiger Prozess unter derselben UID | Kooperative Locks und Besitzprüfungen reichen nicht | Gleiche UID gehört zur Vertrauensgrenze; keine Sandboxing-/Autorisierungsbehauptung |
| Netzdateisystem oder fehlerhafte Hardware-Dauerhaftigkeit | Annahmen über Sperren, Rename und fsync können scheitern | Nur geeignetes lokales Dateisystem einsetzen; Prozessabbruchtests ersetzen keine Power-Loss-Prüfung |
| Viele Konten/Logins oder große Eingaben | Argon-RAM, Dateihashing und Historie verursachen Ressourcenverbrauch | Maximalgrößen existieren; kein Netzwerk-Ratelimiter, keine Quotenverwaltung, keine automatische Bereinigung |
| Ein langsamer autorisierter Prozess hält die Sperre | Andere Nutzeroperationen blockieren | V1 serialisiert lokal und hat keinen Lock-Timeout |
| Unbekannter Nutzer | Früherer Rückgabepfad als bei bekanntem Nutzer | Kein Anspruch auf nutzerunabhängige Antwortzeit; CLI/status dient lokalem Betrieb |

HMAC-Vergleiche nutzen Libsodiums Vergleichsfunktion. Das macht nicht die gesamte Anwendung oder Dateiverarbeitung zeitkonstant. Die erlaubte Passwortmindestlänge von einem Byte ist eine technische API-Grenze, keine sichere Passwortpolicy. Das Addon hat keine Sessions, Challenge-Response-Authentifikatoren oder Netzwerktransportabsicherung.

Die Komposition aus Embedding, Rotation und KDF benötigt eine eigenständige kryptografische Analyse. Die Tests können Implementierungsfehler finden, aber keine Sicherheit gegen alle Angriffe beweisen.

## Quanten-Einordnung

Grover liefert für generische Suche einen quadratischen Vorteil unter geeigneten Oracle-Annahmen, mit erheblichen praktischen Ressourcen- und Parallelisierungsgrenzen. Ein klassischer Secret Store oder ein klassisch erreichbarer Login ist nicht automatisch ein kohärent abfragbares Quanten-Oracle.

Ein unbekannter geheimer Zustand erschwert die Kandidatenprüfung, macht das Erraten des Gesamtgeheimnisses jedoch nicht mathematisch unmöglich. Dimensionen, Dateigröße und Rotation begründen keine Prozentwahrscheinlichkeit oder quantensichere Einstufung. AES-/PQC-Dateiverschlüsselung ist in v1 nicht implementiert.

## Vergleichsmessungen

Reproduzierbare Aufrufe nach aktiviertem Build:

```bash
./build-auth/bench_auth baseline 9
./build-auth/bench_auth embedding 9
```

Beide Varianten behalten Root-Pepper, Nutzergeheimnis und exakt dieselben Argon2id-Kosten (64 MiB, t=3, p=1). Die Baseline ersetzt die 64 HMAC-Blöcke/Rotation/Vektorserialisierung durch eine einzelne HMAC-Zustandsbindung. Gemessen wird eine Ableitung ohne Datei-I/O und ohne Speichercommit. Ein erfolgreicher Login führt zwei Ableitungen aus, Registrierung eine.

Beobachtung auf der bereitgestellten Umgebung, Release-Build, je neun Läufe:

| Variante | Median je Ableitung | Peak-RSS des Prozesses |
|---|---:|---:|
| HMAC/Argon-Baseline | 79,210 ms | 69.044 KiB |
| 1024D-Pipeline | 83,933 ms | 69.036 KiB |

Diese Einzelmessung beweist weder einen stabilen Performanceabstand noch einen Sicherheitsgewinn. Scheduler-/CPU-Einflüsse wurden nicht kontrolliert; es gibt keine Konfidenzintervalle. Die Arbeitsspeicherkosten werden von Argon2 bestimmt. Historie und zusätzliche Zustandslogik schaffen zusätzliche Fehlerflächen, die eine einfache HMAC-/Argon-Lösung nicht benötigt.

**Prüfumgebung:** Die obigen ursprünglichen Messungen wurden zunächst mit temporären ABI-Deklarationen gegen die installierte echte Libsodium-Laufzeit ausgeführt. Anschließend wurden die offiziellen Debian-Entwicklungspakete (1.0.18-1+deb13u1) lokal unter `build-auth-deps/` bereitgestellt; die Prüfsumme des Entwicklungspakets stimmt mit dem APT-Paketindex überein. Frische reguläre Builds mit den unveränderten offiziellen Headern und der offiziellen Bibliothek bestehen in Release und Debug mit UndefinedBehaviorSanitizer jeweils alle acht CTest-Ziele einschließlich 16 CLI-Szenarien. Keine Compilerwarnungen oder Sanitizer-Meldungen. Die frühere Einschränkung „kein bestätigter Build mit offiziellen Headern“ ist damit aufgehoben. Systemweit konnte das Paket wegen `no new privileges` nicht installiert werden. Reproduktionsangaben stehen in [verification.md](history/verification.md).

## Verifikation und Review

- Feste Fingerprint-, Vektor- und Argon-Testwerte wurden unabhängig mit Python hashlib/HMAC und der installierten Argon-Laufzeit berechnet.
- Ergebnisprüfungen bleiben auch mit `NDEBUG` aktiv.
- CLI-Tests prüfen exakte Passwort-/Dateibytes, Fehlversuche, Neustart, parallele Logins, Manipulationen, Pfade, Dateitypen, Backupfehler sowie Terminal-Echo und Signale.
- Systemaufruf-Wrapper prüfen Prozessabbruch und EIO an vier Commitgrenzen, unklaren Commit, kurze Writes sowie Write-/Rename-/Close-Fehler. Sie prüfen echte Dateizugriffe; keine Erfolgs-Mocks.
- Recovery prüft fehlende authentifizierte Vorgänger vor Zielschreibzugriffen und mehrere Nutzer mit indexierter Historienprüfung. Codec-Tests schließen den 256-MiB-Rand und 48-Byte-Envelope-Overhead ein.
- Ein unabhängiger Code-Reviewer fand keine kritische Authentifizierungsumgehung; dies ist kein externes Sicherheitsaudit. Gefundene Recovery-Komplexitäts-, Historien- und Größenrandprobleme wurden mit Regressionstests behoben.

Die [erweiterte Nachprüfung](history/verification.md#erweiterte-sicherheitsprüfung) ergänzt 11/11 Release- und UBSan-Ziele, 15/15 ASan-Ziele ohne LeakSanitizer, vier deterministische Fuzz-Kampagnen mit je 5.000 Eingaben, 118 Lebenszyklus-Fehlerszenarien an 51 Aufrufpositionen, dreimaligen TSan-Parallelitätstest und 16 unabhängige künstliche Krypto-Referenzfälle. Kein Lauf meldete eine akzeptierte falsche Eingabe, einen Parserabsturz, einen verlorenen Versionswechsel oder eine Offenlegung der gezielt gesuchten Testgeheimnisse. Diese Negativbefunde sind auf die getesteten Eingaben und die Umgebung begrenzt. LeakSanitizer war wegen `ptrace` in der Umgebung nicht nutzbar.

Verbleibend: dauerhaftes Corpus-/Langzeitfuzzing, echte Stromausfalltests, Leckprüfung in einer dafür geeigneten Umgebung, unabhängiger Kryptografie-Audit, HSM-/Dienstintegration, Online-Schutzmaßnahmen und Prüfung auf weiteren Toolchains.

Die spätere [gezielte Produktionscode-Prüfung](history/production-audit.md) enthält den bestätigten und behobenen `umask`-Verfügbarkeitsfehler sowie die getrennte Bewertung von öffentlichem Dump, Backup/Restore, beschädigter Historie und Ressourcenverbrauch.

Die [Ressourcenprüfung](history/resource-audit.md) dokumentiert anschließend zwei weitere behobene Backup-Verfügbarkeitsfehler und die weiterhin lineare Kosten- und Sperrwirkung langer aktiver Historien.

## Quellen

- [Libsodium Passwort-Hashing](https://doc.libsodium.org/password_hashing)
- [Libsodium Secretbox](https://doc.libsodium.org/secret-key_cryptography/secretbox)
- [Libsodium Hilfsfunktionen](https://doc.libsodium.org/helpers)
- [RFC 9106: Argon2](https://www.rfc-editor.org/rfc/rfc9106.html)
- [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [NIST PQC-FAQ](https://csrc.nist.gov/projects/post-quantum-cryptography/faqs)
