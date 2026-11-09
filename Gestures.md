# Gestures

Open MyInsta settings by holding the profile's three-line menu button, then choose **Gestures**. V27 on Instagram 447.0.0.55.81 provides six independent controls. All default to off and changes apply immediately.

| Control | When enabled |
| --- | --- |
| Disable Reels Scrolling | Stops swiping between Reels and pulling down to refresh them. Reel buttons remain available. |
| Disable Pull to Refresh | Stops swipe-down refresh in Home Feed, Explore and Reels. Normal scrolling and moving between Reels remain available unless separately disabled. |
| Disable Swipe to Navigate | Stops swipe navigation between tabs and into the camera. Tab buttons and post carousels retain their native handling. |
| Disable Double Tap to Like Posts | Consumes the post double-tap like gesture. The ordinary Like button is unchanged. |
| Disable Double Tap to Like Reels | Skips the like callback while retaining earlier playback and media-interaction overrides. The ordinary Like button is unchanged. |
| Disable Double Tap to Like Comments | Consumes the double-tap like gesture in both inspected comment-row implementations. The ordinary Like button is unchanged. |

Anti-refresh is a gesture control. It does not prevent initial loading, background updates, network requests in general, or refreshes initiated by other native commands. It is independent of swipe navigation and double-tap likes. If Reels scrolling is disabled, Reel pull-to-refresh is also blocked to keep a downward swipe from replacing the current video.

## Confirm before refreshing (v27.0.2)

**Feed > Gestures > Confirm before refreshing** (off by default) asks before a pull to refresh reloads Home, Explore or Reels. A stray swipe then does not lose your place.
