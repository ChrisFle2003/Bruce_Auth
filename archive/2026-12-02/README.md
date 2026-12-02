# Erhaltener Altbestand vom 2. Dezember 2026

`builds/` enthält die bisherigen fünf Build-Verzeichnisse einschließlich erzeugter Programme, CMake-Caches, Testlogs und `verification/`-Protokolle. `docs/README-preview.md` bewahrt die frühere Startseite unverändert auf.

**Die verschobenen CMake-Caches enthalten absolute alte Pfade und sind nicht als Builds am neuen Ort wiederverwendbar.** Neue Builds über die Profile im Repository-Hauptverzeichnis konfigurieren. Die Archive dienen als Nachweis früherer Läufe; darin enthaltene Binärprogramme sind keine aktuelle Auslieferung.

Die [Umzugsliste](../../docs/repository-layout.md) erklärt alle Pfadänderungen. [move-manifest.json](move-manifest.json) enthält die alten/neuen Pfade sowie Prüfsummen der verschobenen Dateien und die Ziele ihrer Symlinks. Es wurden keine dieser Build-Dateien gelöscht.

Bei der anschließenden [Lexikonkorrektur](../../docs/project-generation.md) wurden zusätzlich die unveränderten Vorstände unter `project/lexicon-before-correction.json` und `tools/generate_lexicon_vectors-before-project-fix.py` gesichert. Das Umzugsmanifest beschreibt den damaligen Umzugsstand; aktuelle Quellen dürfen sich anschließend weiterentwickeln.
