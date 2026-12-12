# Nyx Development – versions

Public version list for the Nyx Development resources. The resources themselves are distributed through the CFX Portal and are not part of this repository.

On server start, each resource reads its entry from `versions.json` and reports in the server console whether an update is available.

```json
{
  "nyx_laptop": {
    "version": "1.0.0",
    "date": "2026-12-12",
    "notes": "Short description of the update",
    "url": "Link to the resource on the CFX Portal (optional)"
  }
}
```

## Publishing a new version
1. In the resource, raise `version` in `fxmanifest.lua` and update the CHANGELOG.
2. Upload the resource to the CFX Portal.
3. Here, update `version`, `date`, `notes` (and `url` if needed) of the entry and commit.

Servers running an older version then show a notice on start (and every 6 hours) in the console and in the laptop under Settings > General.
