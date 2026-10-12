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
| Allow Screenshots in DMs | Allows capture on supported restricted DM screens; independent of screenshot-notification suppression |
| Hide View Once Opened | Holds supported opened markers for eligible private media; does not recover consumed or expired media |
| Unlimited View-Once Replays | Extends supported unconsumed replayable media; does not add views to once-only media |
| Keep View-Once Media | Keeps eligible once/replayable media in the supported permanent viewer mode; does not create a durable download |

## Explicit read actions

**Remove Seen Status → options** contains independent **Seen after reply**, **Seen after reacting**, **Mark conversations as read** and **Mark as seen button** choices. They are exceptions for the selected conversation, rather than turning off Ghost Mode everywhere.

With **Keep View-Once Media** enabled, the chat-header button and Seen after reply preserve eligible private media while requesting the conversation receipt. With it disabled, those actions can also mark eligible pending incoming media as seen. Reaction marking remains conversation-only. The inbox **Mark conversations as read** action has its own explicit media-consumption behavior, including when permanent-media protection is enabled. See [Stories and messaging](Stories-and-Messaging) before choosing an action.

**Anonymous Story Viewing → options** can show a manual **Mark as seen** action or mark the selected Story after a successful like, reaction or reply. These actions target that Story; simply opening other Stories does not authorize their receipts.

## Quick toggle and status

Select which privacy options participate in the quick toggle. Hold the Direct button to switch only those selected options; a normal tap still opens Direct. An empty selection changes nothing.

The status option replaces the Direct icon with a ghost while at least one Ghost privacy option is active. Read-action choices do not count as privacy protection. Unread badges remain separate, and disabling the last active option restores Instagram's icon.

These controls affect supported outgoing signals and eligible local media. They cannot retract a receipt already sent or guarantee invisibility through every encrypted chat, live presence API or future server-controlled layout. Available media can be saved separately through [Download Center](Download-Center).
