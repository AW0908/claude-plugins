# impeccable
Kopie von `plugin/` aus [pbakaus/impeccable](https://github.com/pbakaus/impeccable), Commit `0d1c6c67c282c72d9ce8934fa413ccd943304136` (07.12.2026), Engine 4.13.1. Lizenz siehe `LICENSE`. Einzige Änderung: Grok-Manifest entfernt.

## Prüfung (skill-inspector, manuell) – CAUTION ⚠️ (vom Besitzer trotzdem freigegeben)
- Drei Hooks (Sitzungsstart, nach jedem Edit/Write, am Antwortende) starten `scripts/impeccable`.
- Dieser Launcher lädt beim ersten Lauf ein kompiliertes Programm von github.com/pbakaus/impeccable/releases und prüft es per SHA-256 gegen `scripts/engine-checksums.txt`; Cache unter `~/.impeccable`. Inhalt des Programms nicht prüfbar.
- `scripts/live-browser.js` (567 KB, gebündelt) nicht vollständig gelesen.
- Anleitungstexte (`reference/*.md`) unauffällig.
