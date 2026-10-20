# Themes and Live Theme Editor

**MyInsta > Appearance > Themes** manages the color library, global appearance controls and Liquid Glass. **V27** targets Instagram **447.0.0.55.81**, Android 9 (API 28) and later. The goal is consistent colors throughout supported Instagram surfaces; account-controlled or newer renderers can differ.

The Themes screen itself uses the selected appearance for its background, cards, controls and buttons. The active native Instagram palette remains separate from colors being edited in an unsaved draft.

## Appearance and library

| Setting | Behavior |
| --- | --- |
| Appearance | Auto follows Instagram's appearance preference; Light and Dark force a variant |
| Monet | Uses Android 12+ system palette resources, normally derived from the wallpaper; older/unsupported systems use a fixed Material palette |
| AMOLED | Applies pure black to background, surface, raised surface and navigation background in dark mode |
| Theme library | Instagram default, Porcelain, Ocean, Midnight, Pastel, Forest, Earth, Amber, Slate and saved custom themes |

Monet and AMOLED are switches, without an editor or import/export identity. They can be combined. AMOLED also works over any library theme and Instagram default; turning it off restores the underlying colors. It does not modify saved or exported files. Selecting a library theme turns Monet off, while retaining the AMOLED preference.

Monet reads system color resources, without opening the wallpaper image or requesting wallpaper/storage access. System configuration changes and returning to the app refresh its palette. Ordinary Monet dark uses neutral tone 10 for the background, an intermediate surface and tone 20 for raised surfaces; AMOLED alone replaces those roles with pure black.

All eight bundled presets can be edited in place and reset to their originals. Light variants use distinct colored backgrounds and surfaces: cream, blue, lavender, pink, green, sand, gold and blue-gray. Dark variants retain separate background/surface/raised tones; pure black is reserved for global AMOLED. Previously saved preset edits remain intact. Custom themes support creation, editing, duplication, renaming and deletion. Touch and hold a library row for its actions. Import adds a new UUID and offers review before saving; it never overwrites an existing identity.

**Create theme** starts from the active theme's fixed colors, the current Monet palette, or native Instagram colors when Instagram default is selected. Native translucent foregrounds are composited over their background to satisfy the fixed file contract. Global AMOLED is excluded from this snapshot. Each theme has independent light/dark variants, semantic colors and component options.

## Editor and persistence

The editor has **Interface**, **Rings**, **Navigation**, **List rows** and **Liquid Glass** sections. **More colors** includes input-field colors and text on the accent color. Metadata is edited in **Theme details**. Floating sheets and recovery/editor controls follow the existing MyInsta UI and retain safe colors independently of the draft.

**Story rings** exposes all five gradient colors independently for each light/dark variant. All eight bundled themes include five explicit stops. Existing saved themes are upgraded while preserving their appearance and other edits; older two-endpoint imports derive their missing intermediate colors. See [Theme file format](https://github.com/Noctharion/MyInstaAPP/wiki/Theme-Format) for the role names.

| Action | Result |
| --- | --- |
| Preview in Instagram | Temporarily applies a draft; the confirmed selection remains unchanged |
| Save theme | Saves without selecting the theme |
| Save and apply | Saves and makes the theme active |
| Cancel | Discards the draft and restores the confirmed appearance |
| Reset theme | Removes saved overrides for a bundled preset under its existing identity |
| Instagram default | Selects the native color source, retaining global appearance/AMOLED preferences |
| Export theme | Writes the saved color source, overrides and component settings, excluding global preferences |

An in-window editor chip reopens a preview without overlay permission. Undo/redo retains up to 80 edits. A color-picker session is one Undo step; cancelling it restores its initial draft and redo branch. One stable editor panel preserves section scroll positions. Drafts remain in process memory; only saved entries and confirmed settings survive process death.

The library allows up to 100 custom themes, plus built-in overrides and reserved legacy-mode entries. Saved themes use local backup recovery. Global appearance choices are separate and shared across accounts.

## Migration and file compatibility

Schema 1 remains readable. Schema 2 adds field, row and Glass roles and component options. System/seed recipes retain their source and explicit overrides. Imported files cannot change navigation, privacy or global appearance selections.

Saved edits under the old Monet/AMOLED preset IDs become custom entries with deterministic UUIDs and a “saved colors” name. Original files are retained as recovery copies. Other saved presets keep their identities and colors. A previously selected, unedited Monet preset enables the Monet switch; a previously selected, unedited AMOLED preset enables native appearance plus global AMOLED.

Exports retain the theme's source and component settings. **Theme details > Freeze current colors** converts the draft to fixed colors before saving and exporting. A snapshot preserves semantic colors, without guaranteeing identical renderer pixels across versions or devices. See [Theme file format](https://github.com/Noctharion/MyInstaAPP/wiki/Theme-Format).

## Liquid Glass and component controls

Monet and Instagram default have a **Liquid Glass effect** panel inside Themes. These automatic color modes share separate material preferences, without creating a library theme or requiring Save. Saved themes use their own component options. The master switch preserves the selected areas; Reels side buttons are independently optional and off by default.

Navigation uses hardware backdrop blur on Android 12+ and edge refraction on Android 13+ where sampling is available. SurfaceView video and the Story input pill use translucency. Embedded search and DM composers retain opaque material. The Story pill keeps native keyboard geometry and bounds opacity for readable white text.

List row alternation is off by default, with a subtle second color close to the background. It can be selected independently for supported settings and inbox rows. Existing edited presets are retained; **Reset theme** adopts updated bundled colors. Every bundled preset description now names its palette and consistently describes both light and dark variants.

Navigation order, visibility, startup choice, appearance and dimensions use the global **Appearance > Navigation bar** editor, independently of theme files. The theme still supplies navbar colors. General Glass activation and the other supported areas remain here; navbar material can use its own values or Follow general Glass. See [Appearance](https://github.com/Noctharion/MyInstaAPP/wiki/Personalization) for presets, layouts and preview with Apply/Cancel. Glass reserves native Reels overlay and scrubber space above the floating navbar and restores native geometry when disabled. The heading retains its native scrolling behavior.
