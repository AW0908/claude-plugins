# Claude-Plugins (AW0908)

Persönlicher Plugin-Marktplatz für Claude.

## In Claude einbinden (einmalig)
Customize → Plugins → Personal → „+“ → **Add marketplace** → `AW0908/claude-plugins`

Danach erscheinen alle Plugins aus diesem Repo zur Installation. Neue Versionen holst du mit **Update** am Marktplatz.

## Aufbau
```
.claude-plugin/marketplace.json   # Katalog aller Plugins
plugins/<plugin-name>/            # ein Ordner pro Plugin
  .claude-plugin/plugin.json
  skills/<skill-name>/SKILL.md
```
