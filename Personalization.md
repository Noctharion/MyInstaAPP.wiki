# Appearance

**MyInsta > Appearance** groups Themes, Navigation tabs, Fonts & emojis, account suggestions, recommended content, post/Reel buttons and messaging controls for Instagram 447.0.0.55.81. Preference identifiers remain stable.

[Fonts & emojis](Fonts-and-Emojis) provides separate app/chat fonts, ready-to-use fonts, color emoji packs downloaded on first use, text/font imports, creative Direct text and native Story editor fonts. Restart after app/chat/emoji selection changes. Local appearance choices and transmitted creative text remain separate.

## Account and content suggestions

| Page | Independent switches |
| --- | --- |
| Hide Discover people | Profiles, direct-message inbox, Home, Notifications |
| Hide suggested content | Stories, Reels, Threads, posts, other recommendation cards |
| Hide Repost button | Feed, posts outside the Home feed, Reels |
| Hide Save button | Feed, posts outside the Home feed, Reels |

Profile discovery hides the Discover people button. Inbox discovery removes Accounts to follow before its header and rows are constructed. Home discovery filters suggested users from both the Stories tray and feed. Notifications discovery removes the Suggested for you heading, person rows, See all action and associated loading row; ordinary notifications and actual follow requests remain available. These choices do not change one another. Shared discovery requests are suppressed only when all four locations are hidden.

Suggested-content switches filter the displayed feed while preserving native response caches. Stories and Reels switches hide recommendation cards in the feed; the ordinary Stories tray and Reels viewer remain separate Distraction Free choices. Threads covers the native Threads and promotion units. Suggested posts covers recommendation units and media carrying recommendation data; followed posts are preserved when relationship data is available. Other recommendations covers businesses, shops, channels, surveys and related promotion cards. Home remains the native Home feed. If filtering removes every available post, it displays the native empty panel and stops the loading state; disabling the filter allows cached content to return.

The previous Discover people and suggested-content master switches migrate once to the individual choices. Existing individual values are preserved. The new Notifications control is independent and defaults to off. New installations default to off for all these controls. Changes refresh the native main activity on return from settings, without a process-restart reminder.

Save hides the bookmark action without deleting or unsaving media. The Instagram saved library remains available. Feed includes Home, Following and Favorites; posts covers other post viewers. Reels Save and Repost controls hide both the button and its counter. Native eligibility checks remain responsible for rendering when hiding is off. Changes rebuild the main activity once on return from settings, including previously cached components. Reverting all edits avoids the rebuild.

## Navigation tabs

Hold a row's handle and drag to reorder the tabs actually available to the account. Row menus also offer Move earlier and Move later. Switches hide optional tabs; Reset navigation restores native order and visibility. Home and Profile remain visible. Hidden destinations are not blocked: Distraction Free controls that separately.

Native buttons, listeners, badges, selection and accessibility positions are retained. Navigation preferences are separate from theme files and shared across accounts. Importing a theme cannot change navigation order, visibility or content controls.

## Themes and Liquid Glass

Open **Appearance > Themes** for Auto/Light/Dark, Monet, AMOLED and the theme library. Each preset now has a consistent description of its light and dark palette. [Themes](https://github.com/Noctharion/MyInstaAPP/wiki/Themes) explains editing, previews and files.

Liquid Glass is configured inside Themes. Monet and Instagram default share an independent material panel; saved themes use their own component options. The master switch retains selected areas. Reels side buttons are optional and off by default. Navigation uses a hardware backdrop on Android 12+ and edge refraction on Android 13+ when sampling is available. SurfaceView video uses translucency; embedded search and DM composers retain opaque material.

When floating navigation is visible in the same window, the native Reels information overlay and separate playback row reserve its space before layout and mounting. Reels opened from Feed or Explore do not retain that offset when their window has no navbar. The expanded scrubber touch target clears the actual navbar top, keeping seeking accessible. The native Reels heading retains its scrolling animation, with nested title offsets included. In the DM inbox, the Instants preview keeps an 8 dp gap above the visible Glass navbar. Hiding navigation or disabling Glass restores native positions.
