# MyInsta settings

## Current v27.0.1 development

The development settings menu offers Grid and List views of the same controls. Search and the view selector share a row when space permits; narrow windows, larger text and long labels use separate rows. The introduction is smaller than the MyInsta title. The selected presentation is saved locally and preserves feature preferences and defaults.

Personalization, Privacy & control and On Instagram group the feature areas. Backup, Updates, Help & support, Advanced options and About have dedicated MyInsta entries. Related links open the existing control, and Unsent Messages remains available through Messages.

The toolbar's **Support** action and **About → Support MyInsta** open the same optional panel with separate Ko-fi actions for Spartan and Bluepapilte. Support destinations belong to the app and cannot be replaced by imported settings.

Use **Backup** for MyInsta settings exports. Native Instagram DevFlags have their own import/export under **Advanced options → Instagram developer settings**. Selecting the wrong file type points to its dedicated importer before any write. Account-bound file-picker results are rejected after their originating session changes.

**Ghost Mode → Local reading** adds independent, initially disabled conversation-read and media-opened choices. Settings backups can retain those switch preferences but exclude the separate account-bound reading/opening history. See [Local reading](Local-Reading), including its explicit header-action contract. These source changes do not replace the published v27.0.0 release. Actual layout, accessibility, file-picker and browser-handoff acceptance remain device checks.

## Published v27.0.0 reference

Hold the three-line menu button on the Instagram profile to open MyInsta. A normal tap retains Instagram's action.

## Organization

The V27 menu groups its main cards:

| Group | Cards |
| --- | --- |
| Look & Focus | Appearance, Distraction Free |
| Privacy | Ghost Mode, Privacy |
| Media & Interaction | Unsent Messages, Download Center, Feed and profiles, Stories, Instants, Gestures |

The ten main cards display **title → centered scene artwork → description**, with matching artwork for every category. Cards use two columns at normal text sizes and one column for larger text. **More settings** contains Developer Mode, Updates and the role-gated Internal Menu. About remains separate. Search includes names and descriptions of nested controls, groups results by their parent page and uses the same saved preferences as normal navigation.

**Appearance** contains Themes, Navigation tabs and [Fonts & emojis](https://github.com/Noctharion/MyInstaAPP/wiki/Fonts-and-Emojis), followed by individual controls for Discover people, suggested content, Repost and Save. Notes tray, group creation and Notes reshare also belong here. [Appearance](https://github.com/Noctharion/MyInstaAPP/wiki/Personalization) describes the individual locations and content types.

**Distraction Free** keeps the five broad choices: block the Reels viewer, block Home posts, hide the Stories tray, block Explore and block comments. Selective suggestions now belong in Appearance.

**Ghost Mode** groups messaging receipts, Story/live viewing, private media and quick access. **Remove Seen Status** has independent options for Seen after reply, Seen after reacting, Mark conversations as read and the chat-header Mark as seen button. **Anonymous Story Viewing** has independent manual/interaction receipt options. Options arrows work while their parent toggle is off. **Privacy** contains ads, analytics, video cache and opt-in [Like protection](Privacy). [Unsent Messages](https://github.com/Noctharion/MyInstaAPP/wiki/Unsent-Messages) has its own opt-in capture and archive controls.

**Feed and profiles** contains playback, photo quality, text/profile tools and compact navigation. **Stories** contains sound, advance, loops, timestamps, highlights, ring size, mentions and the optional [Story organizer](https://github.com/Noctharion/MyInstaAPP/wiki/Story-Organizer). The mention indicator is under **View Story mentions → options**. **Instants** has six independent controls. Downloads and Gestures retain their dedicated cards. Each control uses artwork matching its function.

## Settings backup

**About → Export** writes one JSON backup through Android's document picker. It contains MOD settings, theme recipes and selection, navigation choices, typography selections and download-folder configuration. The independent **Include developer flags** checkbox defaults unchecked; selecting it includes the current account's saved MobileConfig overrides using the existing Developer Options format.

**About → Import** previews the backup's contents and validates the complete file before writing. **Include developer flags** is also unchecked by default: leaving it off imports settings while preserving the current account's native overrides, even when flags are present in the backup. Selecting it imports the contained flags through the existing Developer Options importer. After saving, choose **Restart now** or **Later**. Import failure attempts to restore the previous preferences, theme files and native overrides.

Accounts, message archives, downloaded media and runtime caches are excluded. Imported font/emoji files and Android document-provider permissions are not transferred. Unavailable typography selections fall back with an explanation, and a destination folder may need to be selected again. Current-account flags are not an export of another account's experiment state.

## Applying changes

Discover people and suggested-content changes apply when returning from settings, without a process-restart reminder. The broader Distraction Free loading controls and ads retain **Restart Instagram** or **Later** where required. That reminder compares final selections, appears once, and does not appear if edits were undone. Search edits and ads changed in Privacy are checked when leaving the settings home screen.

Discover people, suggested content and Save/Repost visibility participate in the appearance refresh on return to Instagram. Rebuilding the native main activity restores controls omitted from cached layouts without restarting the process. Story ring size retains its targeted tray refresh; theme and navigation editors keep their own preview and persistence behavior. App/chat font and emoji changes have a separate restart reminder; Story font library additions remain separate.

**Appearance > Hide Discover people > Hide in notifications** independently removes the Suggested for you people section. Profile photo viewing uses a long press and retains ordinary Instagram taps. The unsupported hidden-like-total option was removed; native counters remain authoritative.

Pages scroll, preserve their position and return through the existing page hierarchy. Search text, the expanded home section and the current page survive activity recreation. Unavailable controls are disabled and do not write preferences.

The download folder picker retains Android's document picker and persistent URI permissions. Cancelling changes nothing. See [Download Center](https://github.com/Noctharion/MyInstaAPP/wiki/Download-Center) for storage choices and [Themes](https://github.com/Noctharion/MyInstaAPP/wiki/Themes) for the theme workflow.

About contains support and release links, community links, maintainer credits and **Export / Import**. Use [Updates](Updates) for release checks and [Translations](Translations) for supported application languages.
