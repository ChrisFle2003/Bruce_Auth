# Hilfsskripte

Vom Repository-Hauptverzeichnis starten:

- `python3 -B tools/generate_lexicon_vectors.py --project project`: Vorschau eines dimensionskonsistenten Projekts aus dem Lexikon. `--apply` schreibt Daten und erzeugt Sicherungen. Standard: 1024 Dimensionen, Seed 42, Skala ±10000. Pseudozufällige Initialisierung, kein ML-Training.
- `python3 -B tools/benchmark_windows.py`: bestehendes Windows-Skript mit festem Programmpfad `out/build/x64-Release/bench_mix_v4.exe`. Es passt zur optionalen Visual-Studio-Konfiguration in `CMakeSettings.json`; hier unter Linux nicht ausgeführt. Vor Nutzung muss dieses Windows-Ziel gebaut sein.

Das Projektlexikon ist bereinigt und enthält `A` bis `F` sowie jede Ziffer genau einmal. Die Projektdateien sind mit 1024 Dimensionen, Skala ±10000 und Seed 42 erzeugt und mit Bruce geladen. [Prüfbericht](../docs/project-generation.md). Die Hilfe ist mit `python3 -B tools/generate_lexicon_vectors.py --help` aufrufbar.

Die Skripte lagen vor der Aufräumaktion als `generate_lexicon_vectors.py` und `benchmark.py` im Hauptverzeichnis. Anschließend wurden im Generator fehlende Core-Definitionen und die erstmalige Erzeugung ohne Manifestdateien korrigiert. Vorhandene Manifeste werden weiter berücksichtigt und nicht überschrieben. Die plattformübergreifenden C++-Benchmarks befinden sich unter `bench/`.
