# Appearance

**MyInsta > Appearance** groups Themes, Navigation bar, Fonts & emojis, account suggestions, recommended content, post/Reel buttons and messaging controls for Instagram 447.0.0.55.81. Preference identifiers remain stable.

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

## Navigation bar (v27.0.1 development)

Open **MyInsta > Appearance > Navigation bar**. This editor brings together **Tabs**, **Appearance**, **Motion** and **Advanced**. Existing navbar customization entries open the same editor.

| Section | Controls |
| --- | --- |
| Tabs | Native tab order, optional-tab visibility and Startup Tab. These choices save immediately. |
| Appearance | Refined or Classic preset, Integrated or Separate Search layout, material source and preview. |
| Motion | Follow system, Reduced motion or No animation; optional slide selection, selection haptics and scroll compaction. |
| Advanced | Icon size, height, width, spacing, bottom distance, native padding, light/dark opacity, blur, saturation and refraction. |

Hold a tab row's handle to reorder it, or use Move earlier/Move later. Home and Profile stay visible. Order, visibility, Startup Tab and previously saved dimensions are retained. Reset tabs, Reset size and Reset appearance have separate scopes.

**Refined** is the new default finish when navbar Glass is already enabled. It does not turn Glass on. It uses a softer capsule edge and upper highlight with a wider moving selection. **Classic + Follow general Glass**, in Integrated layout, selects the previous finish. The Refined starting material is 55% dark/68% light opacity, 18 dp blur, 1.30 saturation and 2 dp refraction on supported Android versions; these are design settings, not a device-quality measurement.

**Integrated** keeps the visible native buttons together. **Separate Search** places Search at the logical end, on the right in left-to-right layouts and on the left in right-to-left layouts. Search is marked fixed in the organizer while separated. Returning to Integrated restores its saved position among the other tabs. If Search is hidden, unavailable or ambiguous, another destination is unknown, or the window is too narrow, the bar uses Integrated without overwriting the requested layout.

Navbar appearance and dimensions are global choices that survive theme changes. The active theme still supplies the colors, and pages retain their AMOLED setting. **Navigation only** uses the navbar's own material; **Follow general Glass** inherits general opacity, blur and refraction while keeping the navbar's saved values available. Glass activation and **Reduce transparency** remain in the general Glass controls. Reduce transparency changes the material; Reduced motion changes animation.

Appearance, motion and size changes use a preview. Choose **Apply** to save or **Cancel** to discard the draft. Leaving with pending changes offers Apply or Discard. Cancelling this draft does not undo tab order, visibility or Startup Tab changes already saved in Tabs. Appearance and dimensions save together; a failed save restores the last confirmed values. Full settings backups include these choices, while exported theme files keep their existing color/component contract.

Advanced material ranges are opacity 20–100%, blur 0–40 dp, saturation 1–1.5 and refraction 0–8 dp. Existing dimension ranges and Native choices remain available. Refraction is now here, and **Compact native navigation padding** retains the previous Feed preference. Controls with no effect in the current state are disabled with an explanation, retaining their values. The preview indicates when available space temporarily limits a requested dimension; minimum touch targets take priority and the saved value is not rewritten.

**Slide to select a tab**, **Selection haptics** and **Compact while scrolling** start off. Sliding is available with Glass active and the bar expanded. Taps and long presses remain native; lifting over a valid button selects it, while cancelling or lifting outside the buttons does not navigate. Haptics require slide selection and respect system settings.

Compaction requires Separate Search and keeps the selected tab and Search visible. It responds to confirmed content scrolling in supported Home, Explore and Direct views. A first tap expands the compact capsule without navigating; reverse scrolling, reaching the top or changing tabs restores it. Reels, fullscreen video, pull-to-refresh and unconfirmed scrolling do not trigger it. Touch exploration suspends sliding and compaction; keyboard focus and navigation transitions also suspend compaction.

Native button actions, long presses, avatars and badges remain attached to their existing objects. The new finish and interactions still require Android checks for animation, gestures, accessibility and visual quality across devices; source, JVM and DEX results do not establish those outcomes.

### Turning tabs off (v27.0.2)

Tabs can be turned off or moved on every screen type, including the ones whose tabs are pages you swipe between. When the new tab set needs it, **Apply** offers **Restart now**, because those screens only rebuild their pages at start. Home and Profile stay visible. The Classic look with Direct in the top bar opens the inbox full screen, as Instagram does; keep Direct in the bar to keep the bar there.

### Startup Tab (v27.0.1 development)

Choose Startup Tab from the native destinations available in the current configuration. It follows tab identity, order and visibility, with a valid Home/visible-tab fallback. Only a fresh normal app-icon launch uses it; notification, link and restored-session destinations retain their native route.
## Themes and Liquid Glass

Open **Appearance > Themes** for Auto/Light/Dark, Monet, AMOLED and the theme library. Each preset now has a consistent description of its light and dark palette. [Themes](https://github.com/Noctharion/MyInstaAPP/wiki/Themes) explains editing, previews and files.

General Liquid Glass activation and other supported areas remain inside Themes. Navbar appearance and material overrides now use Appearance > Navigation bar. Monet and Instagram default share the general material panel; saved themes retain their other component options. The master switch retains selected areas. Reels side buttons are optional and off by default. Navigation uses a hardware backdrop on Android 12+ and edge refraction on Android 13+ when sampling is available. SurfaceView video uses translucency; embedded search and DM composers retain opaque material.

When floating navigation is visible in the same window, the native Reels information overlay and separate playback row reserve its space before layout and mounting. Reels opened from Feed or Explore do not retain that offset when their window has no navbar. The expanded scrubber touch target clears the actual navbar top, keeping seeking accessible. The native Reels heading retains its scrolling animation, with nested title offsets included. In the DM inbox, the Instants preview keeps an 8 dp gap above the visible Glass navbar. Hiding navigation or disabling Glass restores native positions.
