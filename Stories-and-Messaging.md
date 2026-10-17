# Stories and messaging

Open **MyInsta → Stories** for Story controls and **Ghost Mode → Remove Seen Status → options** for conversation receipts. The settings keep related choices independent.

## Stories

| Control | Behavior |
| --- | --- |
| Start Stories with sound | Starts supported Stories with sound; the device's media volume still applies |
| Pause automatic Story advance | Holds a completed Story while keeping manual navigation |
| Loop current Story | Restarts the current Story at completion and takes precedence over pause; manual navigation remains available |
| Story timestamp | Original timestamp, 24-hour time, 12-hour time, or date and time, using the device timezone |
| Hide tray highlights | Hides highlights in supported Home/Reels Story trays independently of profile highlights |
| Hide profile highlights | Hides the profile highlights row; reopen a profile after changing it |
| Highlight cover viewer | Hold a cover or choose View cover photo in the supported native menu |
| View Story mentions | Lists mention accounts supplied with the Story, including hidden mentions present in that data |
| Story ring size | Preview 75%–125%, Apply, Cancel, or reset to native 100% |

**View Story mentions → options** contains an independent **Show mentions indicator** choice, off by default. A tappable @N counts unique supplied mention accounts. Empty lists hide it; hidden Story headers also hide it. The sheet initially displays five accounts and offers Show more. Tap a supplied account to open its profile.

The optional [Story organizer](Story-Organizer) controls account order, viewed handling, Close Friends, age and playback. [Fonts & emojis](Fonts-and-Emojis) covers Story editor fonts.

## Explicit Story receipts

Under **Ghost Mode → Anonymous Story Viewing → options**, Show Mark as seen adds a manual action while anonymous viewing is enabled. Mark as seen after interaction marks the selected Story after a successful like, reaction or reply. A cancelled/failed interaction or removing a like does not send a new viewing receipt. The action stays bound to the selected Story and account.

## Conversation receipts

- **Seen after reply:** requests the captured conversation receipt after a successful reply. Failed sends do not authorize a receipt; newer incoming messages stay outside that captured boundary.
- **Seen after reacting:** successfully adding/changing a reaction can request the captured conversation receipt. Reaction removal does not send a new receipt and cannot retract one already sent. This action remains conversation-only.
- **Mark as seen button:** adds an independent double-check button to the open chat header while Remove Seen Status is enabled. It requests the latest eligible incoming conversation receipt.
- **Mark conversations as read:** exposes an explicit inbox-menu action for the chosen conversation. Open the conversation and retry if necessary metadata is unavailable.

**Keep View-Once Media on:** Seen after reply preserves eligible private media. The chat-header button normally does too; in current development, enabling **Mark media as opened for me** intentionally allows its complete explicit action, including eligible protected-media consumption. Enabling conversation reading alone does not grant that exception. **Keep View-Once Media off:** reply/header actions can also mark eligible pending incoming media up to their captured boundary as seen. Expired, outgoing, consumed and later incoming media are excluded. Reactions remain conversation-only and retain their Keep protection.

The inbox Mark conversations as read action is different: its explicit action can consume eligible unopened incoming view-once/replayable media in the local store even while permanent-media protection is enabled. It does not change the saved protection preference. Receipt requests remain subject to connectivity and native queue delivery.

Local presentation has separate, initially disabled [Local reading](Local-Reading) controls. Automatic markers never perform these explicit receipt actions.

## Upload audio

In an existing Direct conversation, choose **More → Upload audio**. Select one audio file, optionally play the prepared preview, then confirm Send to the displayed conversation. Cancelling sends nothing. Switching accounts invalidates the selection, including switching away and back.

Supported files become native AAC voice messages, with a 0.75-second minimum and five-minute maximum. Empty or incompatible files show an error. Photo/video import retains Instagram's media picker. Available received voice messages can be saved through [Download Center](Download-Center); expired audio is not recovered.

## Instants

**MyInsta → Instants** has six independent choices: New Instants UI, Photo zoom, Swipe to advance, Download button, Upload from gallery and Allow screenshots. They default off. Reopen Instants after changing them; the open session keeps its settings snapshot.

Downloads use Download Center's folder/quality choices. Gallery import selects one compatible photo and shows preparation/confirmation before sending. Screenshot permission and any notification behavior remain separate controls.
