# Translations

MyInsta's own interface follows the language selected **inside Instagram**, including **Follow system**. There is no separate MyInsta language selector.

The current authoring catalogue contains **3,082 entries**: 3,017 strings and 65 plural templates, at source revision **10**, matching the app catalogue of the upcoming v27.1.0. English and European Portuguese are built into the app. The other 48 language files (43 distinct translations plus five system identity variants) contain every entry. No entry was filled with copied English. Settings, help, About, search, downloads, notifications, History, Analyzer, the Unsent archive, Instants, injected menus, themes, fonts, updates and accessibility text use the same system. Search recognizes translated labels and their English equivalents.

Downloadable language packs are at revision **7** (English and pt-PT **10**). A pack can carry text for features that an older app does not have yet; that text is ignored, and text missing from a pack uses English. Labels drawn in buttons, chips, tabs and segments are kept about as short as the English; the [length review](https://github.com/Noctharion/MyInstaAPP/blob/main/translations/review/2026-11-12/LENGTH.md) lists the shortened ones.

IDs, saved states, filenames, message characters, captions, usernames and user-defined theme/font names keep their existing meanings. Brand and font names stay unchanged. Translation does not change the language of another person's content.

## Contribute or correct a language

All translator material is public in **MyInstaAPP**. No access to the private application repository or Android build environment is required.

1. Read the [public contribution guide](https://github.com/Noctharion/MyInstaAPP/blob/main/translations/CONTRIBUTING.md).
2. Start with the [editable template](https://github.com/Noctharion/MyInstaAPP/blob/main/translations/contribute/template.json) and [context guide](https://github.com/Noctharion/MyInstaAPP/blob/main/translations/contribute/context.json). The [English source catalogue](https://github.com/Noctharion/MyInstaAPP/blob/main/translations/source/en.json) is the reference.
3. Edit UTF-8 JSON values while preserving keys and named placeholders such as `{folder}`, `{username}` and `{count}`. Placeholders can move to suit the sentence. Include screen-reader labels and errors.
4. Validate the file with the public [translations tool](https://github.com/Noctharion/MyInstaAPP/blob/main/translations/tools/Translations.ps1), following the contribution guide. It reports coverage and checks the file before preparation.
5. Submit the validated language file/correction through the public repository's contribution workflow.

Plural entries support `zero`, `one`, `two`, `few`, `many` and `other`; **other is required** and each form keeps the entry's named arguments, including `{count}`. Additional languages may be partial: missing entries use English. Delete an untranslated entry instead of publishing an empty value.

## Packs and revisions

Publication creates an immutable `translations/packs/<locale>/<revision>-<sha256>.json` file and updates the [public index](https://github.com/Noctharion/MyInstaAPP/blob/main/translations/index.json). Increase the revision for a published correction and retain older packs. Translation changes for an APK that already includes the system do not require an APK rebuild.

Locale selection prefers an exact pack, then its language/script default, then English. The published exact pt-BR pack is used for Brazilian Portuguese. Other Portuguese variants without an exact pack use the pt-PT default. Simplified and Traditional Chinese can use separate Hans/Hant defaults. Missing entries in a partial pack fall back to English; plural rules follow the entry's language, while displayed numbers and dates follow Instagram's effective locale.

## Offline and updates

Index checks are rate limited, at most daily, and only needed packs are fetched from the fixed public HTTPS source. Files must pass schema, identity, byte-length, SHA-256 and placeholder checks before a valid cache becomes active. Failed downloads retain the last valid translation. English and European Portuguese remain available offline.

Each open page, menu, dialog or notification keeps its language snapshot. A downloaded correction is used on the next opening, avoiding changes to an existing dialog or edit. Translation lookup itself uses memory.

When reporting a wording or layout problem, include the selected Instagram language, the MyInsta version, the screen/control and the text that needs correction. Long labels, larger fonts and right-to-left layouts should be reviewed in the actual app as well as validated in JSON.

## Validation

The translation tool checks strict JSON, schema, keys, placeholders and plurals; every language file has 3,082/3,082 entries. Human/native-speaker review and a full Android language/layout matrix remain pending; please report wording or layout problems as described above.

Checks inside the actual Instagram UI remain to be done for an app language different from the system, Follow system, language-change relaunch, long text, large fonts and right-to-left layouts.
