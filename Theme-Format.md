# Theme file format

Themes use JSON with MIME `application/json` and the suggested suffix `.myinsta-theme.json`. The fields below describe the supported user import/export contract. Schema 1 remains readable; schema 2 adds component options and field, row and Glass color roles.

| Field | Meaning |
| --- | --- |
| `schemaVersion` | Integer 1 or 2; unsupported versions are rejected |
| `engineVersion`, `producer` | Diagnostic metadata |
| `id` | Optional public identity; never an imported storage path |
| `name`, `author`, `description` | Display metadata, limited to 80 / 80 / 512 characters |
| `source` | `manual`, `system` or `seed`; recipes retain their source and explicit overrides |
| `seed` | Opaque base/fallback color |
| `light`, `dark` | Known semantic color roles and their explicit values |
| `components` | Validated row, field and Glass behavior for this theme |
| `amoled`, `glass` | Legacy compatibility fields; global appearance preferences remain separate |

Colors accept `#RRGGBB` and `#AARRGGBB` and export as uppercase ARGB. Transparency is limited by the role's contract. Missing roles inherit generated defaults. Standard unread Story ring colors are independent of native Close Friends and seen styles.

Each `light` and `dark` variant supports five independent ring colors in order: `storyRingStart`, `storyRingColor2`, `storyRingColor3`, `storyRingColor4`, and `storyRingEnd`. All eight bundled examples now contain explicit values for all five stops. Schema 2 remains the export version. Older files containing only the endpoints derive the intermediate colors; the saved library is upgraded once while preserving existing colors and other edits. The editor, preview, native adapters and fixed-color exports use the same five stops.

Component options include subtle alternating rows and their settings/inbox scope, input-field appearance, the Glass master switch, selected material areas, opacity, blur and reduced material. Area selections survive disabling the master switch. Reels side buttons are independently optional. The schema and runtime validate allowed keys, values and bounds.

**Theme details > Freeze current colors** converts a dynamic recipe into fixed colors in the editor draft. Save the draft before export. A frozen theme preserves semantic colors; native renderer pixels can still vary between Instagram versions and devices. Global Monet/AMOLED selections and the automatic modes' separate material preferences are not exported as theme identities.

## Import and persistence

Import always creates a new local identity and presents a review before saving. **Import only** keeps the current selection; **Import & apply** selects the imported theme after saving. Existing library themes and edits are not overwritten. Built-in overrides use allowlisted preset identities; custom entries use UUID filenames.

- Maximum file size: 1 MiB, enforced while reading.
- UTF-8 JSON, unique keys, maximum depth 16, at most 2048 values and 4096 characters per string.
- Metadata rejects control characters; role and component keys are allowlisted.
- At most 100 custom themes, excluding built-in overrides and reserved migration entries.
- Android's document picker supplies streams; general storage permission is unnecessary.
- Local files use AtomicFile recovery; selection uses separate private preferences.

The format contains no executable hooks, Android resource IDs, accounts, messages, tokens or external asset URLs. It cannot alter navigation order, privacy or content-filter preferences. External document providers are not transactional: a failed export may leave an incomplete destination, and the UI reports the failure.

See [Themes](https://github.com/Noctharion/MyInstaAPP/wiki/Themes) for editing and native coverage.
