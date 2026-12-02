# Historische Prüfberichte und Entwicklungsverlauf

Diese Dateien dokumentieren den jeweiligen Stand der Prüfung. Auch ältere Befunde bleiben als Beleg erhalten; ihre Testzahlen sind keine Aussage über den heutigen Gesamtstand. Befehle im Bericht behalten ihre damals verwendeten Build-Pfade. Die alten Build-Bäume und Logs liegen inzwischen unter [archive/2026-12-02/](../../../archive/2026-12-02/README.md); die [Umzugsliste](../../repository-layout.md) ordnet die Pfade zu.

| Reihenfolge | Bericht | Inhalt |
|---|---|---|
| 1 | [Implementierungsverlauf](implementation.md) | Entstehung, frühe Entscheidungen und erste Verifikation |
| 2 | [Verifikation](verification.md) | Offizielle Header, Sanitizer, Parser-Kampagnen und Referenzvergleich |
| 3 | [Produktionscode-Prüfung](production-audit.md) | Gezielte Sicherheits- und Verfügbarkeitsbefunde |
| 4 | [Ressourcenprüfung](resource-audit.md) | Historien, Tempdateien, Snapshot-Kosten und Grenzen |
| 5 | [Sperrzeitprüfung](lock-audit.md) | KDF-Slots und optimistische Aufnahme aktiver Nutzer |
| 6 | [Dauerlast und Fehler-Injektion](stress-audit.md) | Prozessabbrüche und sichere Veröffentlichung der Lockdateien |
| 7 | [Altdatei-Wiederherstellung](legacy-lock-recovery.md) | Begrenzte automatische Reparatur und manuelles Verfahren |

Die aktuelle Bedienungsanleitung steht [eine Ebene höher](../README.md). Neuere Strukturprüfungen stehen in der [Repository-Übersicht](../../repository-layout.md).
