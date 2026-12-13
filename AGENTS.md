# Codex-Arbeitsregeln

Vor jeder Änderung müssen gelesen werden:

- `AI-KOORDINATION.md`
- `CLAUDE.md`, falls vorhanden
- `UEBERGABE.md`, falls vorhanden
- der dort verlinkte offene GitHub-Koordinationseintrag: https://github.com/RonScha/SPK_Seminar_Releases/issues/1

Die Aufgabe darf in jedem Projektbereich liegen. Es gibt keine feste Aufteilung „Codex Homepage“ oder „Claude App“.

Vor dem ersten Edit prüft Codex aktive Aufgaben und trägt die eigene Aufgabe mit Agent, Thema, Branch, Worktree und betroffenen Pfaden als Status `AKTIV` ein. Bei überlappenden Pfaden, gemeinsamen Schnittstellen, Versions-/Release-Dateien oder unklarer Übergabe wartet Codex und ändert keinen Code. Bei getrennten Pfaden arbeitet Codex in einem eigenen Worktree und Branch.

Am Ende führt Codex die Projektprüfungen aus, aktualisiert den Koordinationseintrag mit Status `FERTIG`, Commit, Tests und Pull Request und hält die projektspezifischen Regeln ein.