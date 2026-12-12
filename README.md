# Nyx Development – Versionen

Öffentliche Versionsliste der Ressourcen von Nyx Development. Die Ressourcen selbst werden über das CFX Portal verteilt und liegen nicht in diesem Repository.

Beim Serverstart liest jede Ressource ihren Eintrag aus `versions.json` und meldet in der Serverkonsole, ob ein Update verfügbar ist.

```json
{
  "nyx_laptop": {
    "version": "2.6.0",
    "date": "2026-12-12",
    "notes": "Kurze Beschreibung des Updates",
    "url": "Link zur Ressource im CFX Portal (optional)"
  }
}
```

## Neue Version veröffentlichen
1. In der Ressource `version` in `fxmanifest.lua` erhöhen und den CHANGELOG ergänzen.
2. Ressource im CFX Portal hochladen.
3. Hier `version`, `date`, `notes` (und ggf. `url`) des Eintrags anpassen und committen.

Server mit älterer Version zeigen danach beim Start (und alle 6 Stunden) einen Hinweis in der Konsole und im Laptop unter Einstellungen > Allgemein.
