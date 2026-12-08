# ui-ux-pro-max
Kopie aus [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill), Commit `ad81b313fe9708039bde40a286605540bab736e9` (07.12.2026), Lizenz MIT. Einzige Änderung: Testordner `scripts/tests` entfernt.

## Prüfung (skill-inspector, manuell) – APPROVE ✅
Python-Skripte (search.py, core.py, design_system.py, preview.py, reasoning_contract.py) nutzen nur die Standardbibliothek: kein Netzwerk, keine Unterprozesse, kein eval. Schreibzugriff nur auf Wunsch (`--persist`) in `design-system/<projekt>/` im Projektordner bzw. eine Vorschau-HTML im Temp-Ordner; Pfadnamen werden gegen Path-Traversal bereinigt. Daten sind CSV/JSON. Hinweis: Auslöser ist breit (jede UI-Arbeit) und es braucht Python 3. Kein SkillSpector-Scan gelaufen.
