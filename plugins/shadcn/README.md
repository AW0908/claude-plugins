# shadcn
Kopie von `skills/shadcn` aus [shadcn-ui/ui](https://github.com/shadcn-ui/ui), Commit `c666d3cf934de461faf5ebfb24717cf06ab3bbd5` (08.12.2026), Lizenz MIT. Weggelassen: `evals/`, `agents/`.

## Prüfung (skill-inspector, manuell) – CAUTION ⚠️
- Beim Laden führt der Skill automatisch `npx shadcn@latest info --json` im Projekt aus (lädt die jeweils neueste CLI von npm).
- `allowed-tools` erlaubt `npx|pnpm dlx|bunx shadcn@latest *` ohne Rückfrage (kann Komponenten-Dateien ins Projekt schreiben).
- `scripts/showcase-coverage.mjs` liest nur Dateien. Restliche Dateien: Text und Beispiel-TSX. Kein Hook.
