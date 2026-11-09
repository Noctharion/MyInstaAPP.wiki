# Privacy

Open **MyInsta → Privacy**. The independent master switches default off on a new installation. Changes affect subsequent operations; reload an open view to remove advertising already inserted before enabling a filter.

| Setting | Behavior |
| --- | --- |
| Disable ads | Filters supported sponsored content in Home, Following, Favorites, Reels and Stories, and identified ad requests |
| Disable analytics | Suppresses identified telemetry requests, removes supported tracking parameters from copied Instagram links, and prevents supported contacts/location onboarding prompts |
| Disable video cache | Uses the supported player's network path for newly opened video streams |
| Like protection | Holds eligible new post/Reel likes for a cancellable grace period |

## Like protection

The master switch defaults off. Its options keep **Posts** and **Reels** independent. Choose **3, 5 or 10 seconds**, with 5 seconds initially selected, and whether to show the themed **Undo** notice. Double-tap blockers in [Gestures](Gestures) remain separate.

The heart animation and local count update immediately. Unliking within the grace period cancels the held new like; Undo also restores the local heart/count state. Likes already sent retain Instagram's normal unlike behavior. An uncancelled like can notify normally after dispatch.

Leaving the foreground, switching accounts, destroying the originating screen or disabling the applicable protection cancels pending likes. Cancelled likes are not saved for a later restart. Comment likes and unsupported native paths keep their existing behavior.

## Whole-app lock (v27.0.2)

**Privacy > Lock > Ask again** chooses when the whole-app lock asks again: **Every time** (default), **After 1 minute** or **After 5 minutes**. It only asks when you come back to Instagram from another app or the home screen, never while you are using it.

## Ads and analytics

Ad filtering does not remove organic content. Already displayed content can require a refresh, and alternate delivery paths may differ.

Copied-link cleanup preserves essential media/Story identifiers, carousel positions and fragments while removing supported tracking parameters. External links, arbitrary text and malformed input are preserved. This affects supported plain-text copy actions, rather than every share payload.

Disable analytics also prevents supported contacts/location onboarding entry screens. It does not grant or revoke Android permissions; manual permission settings retain their normal flow. Close an onboarding screen already open when changing the option.

## Video cache

Disabling the supported disk-cache path can increase mobile-data use. Existing cached files are not deleted. Thumbnail caches, other player backends, app databases and downloaded media remain separate.

These controls cover identified integrations. They do not remove existing server records or promise anonymity. Use [Ghost Mode](Ghost-Mode) for receipt/viewing choices and [Distraction Free](Distraction-Free) for content visibility.
