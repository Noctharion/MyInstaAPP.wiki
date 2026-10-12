# Developer tools

Open **MyInsta → More settings → Developer Mode**. These are advanced controls for the supported Instagram base; local developer surfaces do not grant Instagram employee permissions or server capabilities.

## Native Developer Options

- **Enable developer options:** hold Home to open Instagram's native Developer Options. The switch defaults off.
- **Show employee tools:** enables supported local developer surfaces. Server-side permissions remain independent.
- Readable experiment names use native metadata and the bundled matching name map. Names help identify entries; they do not change experiment IDs or values.

Experiment availability and meaning can change with the Instagram base, account or server configuration. A readable name from another version is not proof that the same parameter has identical behavior. MyInsta does not promise that Force Name Download will return fresh server names.

## Export and import overrides

Use Android's document picker to export custom overrides or current experiment settings as JSON. Save a backup before importing changes.

Imports offer full replacement, merging while retaining existing values, or merging with imported values taking precedence. Merge choices operate per parameter. Files are validated before an atomic write and retain a previous-file backup. Restart Instagram afterward.

The importer accepts supported numeric override files, including optional names after IDs and the reserved legacy section. Files must be valid UTF-8 JSON and at most 32 MiB. Unsupported formats leave the current settings unchanged and display a reason. Diagnostic name/ID reports are separate from importable overrides.

The [About settings backup](Settings) can optionally include the current account's developer flags. That checkbox is off by default. Leaving it off during import preserves native overrides while importing ordinary MOD settings.

## Membership and Internal Menu

The owner-controlled public membership data can add local MyInsta badges while preserving official Instagram verification. These display additions do not grant verification by Instagram.

Internal Menu is separate from Developer Mode and is available only to the signed-in account with the corresponding MyInsta role. It provides restricted diagnostic actions. A normal account cannot enable restricted access through a saved preference.

For ordinary appearance and content choices, start with [Settings](Settings) and use the dedicated controls. Change advanced experiments only when you understand their purpose and how to restore the previous configuration.
