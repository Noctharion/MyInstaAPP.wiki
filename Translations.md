# Translations

Translation support is being prepared for **MyInsta v27.0.1**. MyInsta's own interface follows the language selected **inside Instagram**, including **Follow system**. There is no separate MyInsta language selector. A released APK must include the translation system to use these language packs.

The current authoring catalogue contains **1,748 entries**: 1,730 strings and 18 plural templates, at source revision **2**. English and European Portuguese are complete and synchronized with the application bundle for offline first use. The other **48 authoring files retain 1,708 entries each**; the 40 new Hidden Chats entries and changed existing wording await translation/review in those locales. No missing entries were filled with copied English, and no new locale was added. The existing 45 primary source catalogues and five documented system identity variants remain the supported authoring set. Other locales use the existing downloaded-pack mechanism. Settings, help, About, search, downloads, notifications, the Unsent archive, Instants, injected menus, themes, fonts and accessibility text use the same system. Search recognizes translated labels and their English equivalents.

The existing immutable downloadable packs and index remain unchanged at **revision 1**, with **1,598 entries** each. The new source entries await a later pack preparation/release; an older pack uses English fallback for missing new keys. Existing immutable paths were not overwritten. Source revision 2 is not a claim that those new downloadable packs have been published.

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

## Development validation

The authoring validator accepts partial coverage while checking strict JSON, schema, keys, placeholders and plurals. English and pt-PT have 1,748/1,748 entries; the 48 pending files have 1,708/1,748 entries (97.7%) and retain their existing translations. Technical validation does not complete their missing entries or certify revised meanings. Earlier per-entry independent review records describe the revision-1 delivery and do not certify the current delta. Human/native-speaker review and a full Android language/layout matrix remain pending. Existing delivery pack bytes and the index are preserved. Earlier cache, fallback, corruption, compatibility and Android ICU/bidirectional probes retain their original evidence scope. Build and serialized APK checks do not establish Android rendering or document-provider behavior for the current UI.

Validation inside the actual Instagram UI remains pending: choosing an app language different from the system, Follow system, language-change relaunch, long text, large fonts and right-to-left layouts. These development builds do not replace the published v27.0.0 release.
