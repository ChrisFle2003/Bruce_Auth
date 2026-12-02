# Protokoll bruce-auth-v1

Alle Integerfelder werden unsigned in Big Endian codiert. `LP(x)` ist `uint32_be(len(x)) || x`; Text wird als exakte Bytes ohne Unicode-Normalisierung behandelt. `D(label) = LP("bruce-auth-v1") || LP(label)`. Feste Versionskennungen und genaue Längen sind verpflichtend; zusätzliche Bytes werden abgewiesen.

## Ableitung

```text
file = SHA256(exakte Dateibytes)
F = SHA256(D("fingerprint") || LP(user) || LP(password) || file)
B[j] = HMAC-SHA256(seed, D("embedding") || F || uint64_be(version) || uint32_be(j))
        für j=0..63
r = F[0] & 15
```

Die 2048 Bytes aus B[0] bis B[63] werden in Big-Endian-16-Bit-Wörter zerlegt. Jedes Wort wird um r Bits links rotiert, auf 16 Bits maskiert und bijektiv als vorzeichenbehafteter Wert interpretiert: `x <= 32767 ? x : x-65536`. Es gibt keine Clamp- oder Fließkommaoperation. Die Ausgabe sind genau 1024 Koordinaten, jeweils wieder als Big-Endian-16-Bit-Zweierkomplement codiert (`V`).

```text
pepper = HMAC-SHA256(root, D("pepper") || LP(user))
P = HMAC-SHA256(pepper, D("credential") || LP(user) || uint64_be(version) || F || V)
verifier = Argon2id-v1.3(P, zufälliges Salt[16], m=65536 KiB, t=3, p=1, output=32)
```

Der vollständige Fingerprint bleibt enthalten. Die Rotation ist keine eigenständige kryptografische primitive. Das „Embedding“ ist eine geheimnisgebundene pseudozufällige Darstellung, kein trainiertes semantisches Modell.

Der Vergleichsbenchmark ersetzt V durch `HMAC-SHA256(seed, D("baseline-state") || F || uint64_be(version))` und verwendet den separaten äußeren Domainnamen `baseline`; Root-Pepper, Nutzergeheimnis und Argon-Kosten bleiben erhalten. Die zwei Protokolle sind absichtlich inkompatibel.

## Binärdateien

| Datei | Inhalt nach 8-Byte-Magic |
|---|---|
| `.root`, `BRROOT01` | Store-ID[32], Root-Key[32] |
| `.pair`, `BRPAIR01` | Store-ID[32] |
| `.ready` | genau Store-ID[32], keine Magic |
| öffentlich, `BRPUB001` | LP(user), Version u64, Suite u32=1, m u32=65536, t u32=3, p u32=1, Salt[16], Verifier[32], Vorgängerhash[32], Vorgängerkette[32] |
| aktiv, `BRACTV01` | Store-ID[32], LP(user), Version u64, Seed[32], öffentlicher Hash[32], Kette[32], MAC[32] |

Öffentlicher Dateiname: `r-` plus SHA256 des gesamten öffentlichen Records als 64 kleine Hexzeichen. Aktiver Dateiname: `u-` plus SHA256 der Nutzernamenbytes. Dateinamen enthalten keine Pfadkomponenten aus Eingaben.

```text
integrity_key = HMAC-SHA256(root, D("integrity") || LP(""))
active_mac = HMAC-SHA256(integrity_key, alle aktiven Bytes vor dem MAC)
chain = SHA256(D("chain") || previous_chain || public_record_hash)
```

Version eins hat zwei Null-Vorgängerfelder. Nach erfolgreichem Login erhält die nächste Version einen unabhängigen zufälligen 32-Byte-Seed und ein neues Salt. Alte Seeds werden nicht absichtlich als Historie gespeichert; alte Snapshots und Betriebssystemartefakte können sie trotzdem enthalten.

Öffentliche Records: maximal 4096 Bytes; aktive/sonstige Secret-Records maximal 512 Bytes. Die Codecgrenzen sind enger als allgemeines JSON. Versionsüberlauf wird abgewiesen.

## Commit

Unter Prozessmutex und exklusivem `flock`:

1. Aktuellen privaten Record, MAC, öffentlichen Hash und Metadaten prüfen.
2. Kandidaten prüfen; bei Fehler keine Auth-Zustandsänderung.
3. Nächsten öffentlichen Record exklusiv schreiben, Datei `fsync`, DB-Verzeichnis `fsync`.
4. Neuen privaten Record in neue `.tmp-…`-Datei schreiben, Datei `fsync`, Dateischluss prüfen.
5. Mit `renameat` aktivieren; Secret-Verzeichnis `fsync`.

Der Rename ist der logische Commit. Fehler im letzten Schritt ergeben `CommitUnclear`; es wird niemals automatisch zurückgerollt. Init/Restore veröffentlichen den letzten Ready-Marker ebenfalls mit atomarem Rename. Vollständige Power-Loss-Dauerhaftigkeit hängt vom Dateisystem und Speichersystem ab.

## Backup

`BRBACK01 || nonce[24] || secretbox_MAC[16] || ciphertext` verwendet Libsodium Secretbox (XSalsa20-Poly1305) mit neuem zufälligem 32-Byte-Schlüssel. Der Klartext ist:

```text
BRSNAP01 || entry_count[u32] || entries
entry = section[u32: 0=DB,1=Secret] || LP(validierter Dateiname) || LP(Dateiinhalt)
```

Maximal 1.000.000 Einträge und 256 MiB Klartext. Keine Archive mit frei extrahierbaren Pfaden. Doppelte Namen, fremde Sections, falsche Größen, unbekannte Suite, falsche Hashes/MACs, Storevertauschungen und unvollständige Historien werden vor Zielschreibzugriffen abgewiesen. Restore indexiert Records und prüft jede aktive Vorgängerkette bis Version eins.

`.lock`, `.ready` und `.tmp-…` werden nicht archiviert; Ready-Marker werden nach vollständigem Schreiben neu erstellt. Sperr- und temporäre Dateien sind keine historischen Authentifikatoren.
