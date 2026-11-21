# Ghost Mode

Open **MyInsta → Ghost Mode**. Choose the privacy controls individually, and use each options arrow to configure related actions even while its parent switch is off. Preferences are shared across accounts in the same installation.

| Control | Scope |
| --- | --- |
| Remove Typing Status | Suppresses the typing signals covered by the messaging integration |
| Remove Seen Status | Holds automatic conversation read receipts; explicit actions below remain separate |
| Listen to voice notes secretly | Suppresses the supported voice-played job; cannot undo a receipt already sent |
| Anonymous Story Viewing | Holds the supported Story view receipts; optional explicit marking is configured separately |
| Anonymous Live Viewing | Suppresses the supported live heartbeat path; initial presence, viewer counts and alternate live paths can differ |
| Disable Screenshots Detection | Suppresses supported screenshot-notification paths; marked experimental/alpha in the interface |
| Allow Screenshots and Screen Recording | Screenshots and screen recording work anywhere in Instagram: DMs and the chat list, view-once media, Stories, Reels, profiles, dialogs and popups. Instagram is not told: screenshot events are dropped and its screen-recording detection stays off. MyInsta's own locked areas (hidden chats, PIN screens, the vault) stay protected. |
| Hide View Once Opened | Holds supported opened markers for eligible private media; does not recover consumed or expired media |
| Unlimited View-Once Replays | Extends supported unconsumed replayable media; does not add views to once-only media |
| Keep View-Once Media | Keeps eligible once/replayable media in the supported permanent viewer mode; does not create a durable download |

## Explicit read actions

**Remove Seen Status → options** contains independent **Seen after reply**, **Seen after reacting**, **Mark conversations as read** and **Mark as seen button** choices. They are exceptions for the selected conversation, rather than turning off Ghost Mode everywhere.

With **Keep View-Once Media** enabled, Seen after reply preserves eligible private media while requesting the conversation receipt; reaction marking remains conversation-only. The header button normally preserves that protection too, but current development intentionally allows the complete explicit native action, including protected-media consumption, when **Mark media as opened for me** is enabled. Conversation reading alone does not enable that exception. The inbox **Mark conversations as read** action retains its complete explicit media-consumption behavior. See [Local reading](Local-Reading) and [Stories and messaging](Stories-and-Messaging) before choosing an action.

**Anonymous Story Viewing → options** can show a manual **Mark as seen** action or mark the selected Story after a successful like, reaction or reply. These actions target that Story; simply opening other Stories does not authorize their receipts.

## Local reading (v27.0.1)

**Ghost Mode → Local reading** has independent **Mark conversations as read for me** and **Mark media as opened for me** switches, both initially off. They record device-only evidence after verified reading or successful visible opening and adapt supported highlights/indicators. Opening a conversation never marks its media opened. New messages still need their own evidence. Unread filters/counts, the native participant/status media subtitle and Android notifications remain unchanged.

These switches do not join the Ghost preset or active-protection indicator, and automatic markers create no receipt queue or consumption action. Their history is separated by account and excluded from settings backups. See [Local reading](Local-Reading) for supported players, explicit Mark as unread, the separate manual header exception and the pending device-validation boundary.

## Quick toggle and status

Select which privacy options participate in the quick toggle. Hold the Direct button to switch only those selected options; a normal tap still opens Direct. An empty selection changes nothing.

The status option replaces the Direct icon with a ghost while at least one Ghost privacy option is active. Read-action choices do not count as privacy protection. Unread badges remain separate, and disabling the last active option restores Instagram's icon.

These controls affect supported outgoing signals and eligible local media. They cannot retract a receipt already sent or guarantee invisibility through every encrypted chat, live presence API or future server-controlled layout. Available media can be saved separately through [Download Center](Download-Center).
