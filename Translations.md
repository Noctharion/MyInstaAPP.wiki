# Translations

Translation support is being prepared for **MyInsta v27.0.1**. MyInsta's own interface follows the language selected **inside Instagram**, including **Follow system**. There is no separate MyInsta language selector. A released APK must include the translation system to use these language packs.

The initial catalogues contain **1,322 entries**: 1,304 strings and 18 plural templates, complete in English and European Portuguese. Both are bundled for the first offline opening. Settings, help, About, search, downloads, notifications, the Unsent archive, Instants, injected menus, themes, fonts and accessibility text use the same system. Search recognizes translated labels and their English equivalents.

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

Locale selection prefers an exact pack, then its language/script default, then English. Initially, pt-BR uses the pt-PT language default until an exact pack is supplied. Simplified and Traditional Chinese can use separate Hans/Hant defaults. Missing entries in a partial pack fall back to English; plural rules follow the entry's language, while displayed numbers and dates follow Instagram's effective locale.

## Offline and updates

Index checks are rate limited, at most daily, and only needed packs are fetched from the fixed public HTTPS source. Files must pass schema, identity, byte-length, SHA-256 and placeholder checks before a valid cache becomes active. Failed downloads retain the last valid translation. English and European Portuguese remain available offline.

Each open page, menu, dialog or notification keeps its language snapshot. A downloaded correction is used on the next opening, avoiding changes to an existing dialog or edit. Translation lookup itself uses memory.

When reporting a wording or layout problem, include the selected Instagram language, the MyInsta version, the screen/control and the text that needs correction. Long labels, larger fonts and right-to-left layouts should be reviewed in the actual app as well as validated in JSON.
