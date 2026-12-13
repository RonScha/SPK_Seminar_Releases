# Zusammenarbeit zwischen Claude und Codex

Diese Datei ist für beide KIs verbindlich. Dieses Repository enthält Auslieferungsdateien. Quellcode wird in einem Quellcode-Repository bearbeitet; Veröffentlichungen werden mit der zugehörigen Quellaufgabe abgestimmt.

## Keine feste Zuständigkeit

Die Aufgabe bestimmt den Arbeitsbereich, nicht die KI. Claude darf die Vereins-App bearbeiten, Codex darf die Homepage bearbeiten – und umgekehrt. Namen wie `claude/...` und `codex/...` kennzeichnen nur die arbeitende KI und das konkrete Thema.

## Vor jeder Änderung

1. `CLAUDE.md`, `AGENTS.md` und – falls vorhanden – `UEBERGABE.md` lesen.
2. Den offenen Koordinationseintrag lesen: https://github.com/RonScha/SPK_Seminar_Releases/issues/1
3. Alle Kommentare mit Status `AKTIV` oder `WARTET` prüfen.
4. Die eigene Aufgabe als neuen Kommentar eintragen, bevor eine Datei geändert wird:
   - Agent: Claude oder Codex
   - Aufgabe und Unterbereich
   - Branch und Worktree
   - betroffene Pfade
   - Status: `AKTIV`
   - erwartete Übergaben oder Abhängigkeiten
5. Überschneidet sich ein Pfad, eine gemeinsame Schnittstelle, eine Versionsdatei, eine Migration, eine Konfiguration oder ein Release mit einer aktiven Aufgabe, wird nicht editiert. Stattdessen Status `WARTET` eintragen und auf die Übergabe warten.

## Branches und Worktrees

- Arbeiten mehrere KIs gleichzeitig im selben Repository, bekommt jede Aufgabe einen eigenen Branch und einen eigenen Worktree.
- Branch-Muster: `claude/<kurzes-thema>` oder `codex/<kurzes-thema>`.
- Ein Branch darf nie gleichzeitig in zwei Worktrees ausgecheckt sein.
- Bei rein nacheinander ausgeführten Aufgaben darf nach `git pull --ff-only` der normale Checkout auf `main` verwendet werden.
- Ein Worktree wird erst nach sauberer Übergabe und geprüftem Pull Request entfernt.

## Abschluss

Vor der Übergabe:

1. die vorgesehenen Tests und Prüfungen aus den Projektregeln ausführen;
2. den Koordinationseintrag mit Status `FERTIG`, Commit, Tests und Pull Request ergänzen;
3. Änderungen committen und nach dem im Projekt festgelegten Verfahren pushen;
4. gemeinsame Dateien und offene Risiken ausdrücklich nennen.

Alte Kommentare werden nicht gelöscht. Jede neue Meldung ist eine neue Momentaufnahme.