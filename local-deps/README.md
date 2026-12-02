# Lokale Build-Abhängigkeiten

`libsodium/` enthält die bereits vorhandenen, lokal entpackten offiziellen Debian-Dateien von Libsodium 1.0.18. Sie lagen vor der Aufräumaktion unter `build-auth-deps/`. Es wurde kein Paket neu installiert oder heruntergeladen.

Dieser lokale x86-64-Bestand ist kein portables, im Repository verwaltetes SDK und wird von `.gitignore` ausgeschlossen. Für diese Arbeitskopie verwendet `cmake --preset auth-local-release` automatisch passende pkg-config-Pfade. Auf anderen Rechnern vorzugsweise die Entwicklungsdateien des eigenen Systems bereitstellen und `auth-release` verwenden.
