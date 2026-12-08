# taste-skill (design-taste-frontend)
Kopie von `skills/taste-skill` aus [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill), Commit `952435f63acece7d2fcb4b4d3c1786c1c43603e0` (27.11.2026), Lizenz MIT. Braucht Node 22+ und Chrome/Edge/Chromium.

## Prüfung (skill-inspector, manuell) – CAUTION ⚠️ (vom Besitzer trotzdem freigegeben)
- Stop-Hook im Skill sucht `gate.mjs` u. a. unter `$HOME/.claude/skills/…` und startet es mit Node.
- Viele Node-Skripte mit Datei-, Prozess- und Netzzugriffen (Fotos/Schriften von Wikimedia, picsum, Google Fonts, jsDelivr); `scripts/consistency.mjs` (~1 MB) nicht vollständig gelesen.
- Breiter Auslöser: greift bei praktisch jeder Website-Arbeit.
