# Local reading

This page describes the current **v27.0.1 development** feature for Instagram 447. It does not change the scope of previously published releases. Open **MyInsta → Privacy → Local reading**.

| Setting | Local result |
| --- | --- |
| Mark conversations as read for me | Removes the supported inbox unread highlight when the exact known incoming messages covered by a verified reading event have local read evidence |
| Mark media as opened for me | Removes the supported unopened indicator for the particular incoming photo or video after a verified successful visible opening |

The inbox title, digest and unread dot update together after a confirmed local read. The preview and matching timestamp describe the current native message head, using Instagram's own text and time formatters; older pending media and exact or capped unread counts no longer replace that preview. Read text and timestamps use the native read color. The pending-media play indicator disappears after all items in the complete current native pending set have confirmed local openings. Retained rows use the newest accepted message data for both the preview and this indicator. Unknown or new media keeps the indicator. Retained media remains playable inside the conversation. These drawing changes do not alter native unread state or send a receipt.

Both switches default **off** and work independently. They do not join the Ghost quick-toggle selection or count toward its active-protection icon. Preferences are shared within the installation; reading history is separated by account, conversation and message.

## Reading and opening are separate

Conversation evidence comes from Instagram's existing visible-message reading decision, with the same account, conversation, item and stable visible position in a focused window. It records the exact known incoming text and visual-message identities covered by that event. It does not assume that entering a conversation reads its complete server history. New messages arriving during or after an older event need their own evidence, including messages inserted below an older read boundary. A server response that still says unread does not erase an existing local marker.

Opening a conversation, binding a row, prefetching or loading a thumbnail never marks its media opened. Photos need a successful full-image load followed by the current visible frame. Supported videos need the matching native rendered-frame event and visible viewer frame. Failures, cancellation, preparation, buffering and obsolete callbacks do not qualify. Delayed callbacks must still match their original account, conversation, item and opening attempt.

Conversation reading does not require opening its media. A conversation can therefore lose its local unread highlight while an individual protected item keeps its unopened indicator. With both switches enabled, a successful visible opening also marks that exact incoming media item locally read, including when opened directly from the inbox. It does not mark any other message read; media-only mode remains independent. A fresh successful reopening can restore that item's read marker if needed. Automatic local markers do not send or queue receipts, grant transport exceptions, consume media, reduce replay availability or change Keep View-Once Media.

## Supported presentation and limits

The integration adapts the verified final inbox drawing branches, Compose media thumbnail and legacy photo overlay. An independent local revision refreshes those supported displays without changing Instagram's stored models or global seen/unopened predicates. Missing or incomplete native metadata keeps Instagram's original presentation.

Unread filters and counters remain native, including remote aggregates whose composition is unknown. The inbox participant/status media subtitle also remains native because it is not a complete message boundary. These surfaces can therefore disagree with a local row highlight. Android notifications, notification cancellation and launcher badges are unchanged. The recipient's **Seen** status on messages you sent is unchanged.

The video observer supports the inspected in-process synchronous MediaCodec path. Other players, separate processes, ambiguous source/period mappings and unproved replay paths retain their native unopened indication. This is not universal video-player coverage.

An explicit native **Mark as unread** clears local conversation-read evidence for that conversation and preserves separate media-opened evidence. Switching accounts cannot apply a previous account's unfinished event. Turning either option off restores native presentation and invalidates unfinished observations; it does not send or synchronize local history. Later native behavior remains governed by the existing receipt and media-protection options.

## Explicit receipt actions

The automatic markers above are separate from real manual receipt actions. In current development, enabling **Mark media as opened for me** also allows the chat-header **Seen / Mark as seen** button to perform the complete explicit native action, including eligible protected-media consumption even with **Keep View-Once Media** enabled. Enabling conversation reading alone does not grant this exception.

The inbox **Mark conversations as read** action already performs its complete native manual action. **Seen after reply** and **Seen after reacting** retain their existing Keep View-Once Media protection; reactions remain conversation-only. These actions still depend on their existing settings, captured message boundary, native queues and connectivity. Using a manual action is not a local-only read.

## Device history and verification

MyInsta stores only account, conversation and message identifiers with retention times in its own device storage. It stores no message content, tokens or media URLs. History is bounded to 90 days, 10,000 items overall and 512 per conversation. Forgetting an old marker restores native presentation. Storage work runs away from inbox drawing and scrolling; a failed write never falls back to a receipt or consumption action, though unsaved evidence can be lost after restart.

Settings backups can retain the two switch choices but exclude this history. The history is not exported automatically, externally synchronized or transferred to another device.

Recreating the app's screen with the same active account session preserves its current verified message coverage. A reproduced screen-recreation bug had restored unread appearance while the saved read/opened markers were still present. Source coverage now follows the account-session identity; unfinished reading/opening callbacks still expire with their original screen. Logout and account changes require fresh coverage.

Host tests and exact native-hook checks cover event attribution, persistence, presentation and separation from receipt/consumption paths. The earlier signed ARM64 UnClone candidate was checked on the Fold after screen recreation and a cold process restart: the four reported inbox rows retained native read styling, current-message previews and matching timestamps without unread dots, counts or pending-media play indicators. Saved read/opened markers were restored, and instrumented receipt authorization and sending counters stayed zero during the checks. Both signed ARM64 variants passed the 20 canonical artifact gates; Clone was not installed. Other devices, unsupported players and recipient/server behavior remain unverified. The claim is limited to automatic local reading not changing native state or generating additional receipts; it does not make a broader claim about what Instagram or Meta can observe.

The final October 19 signed ARM64 UnClone was then checked on the S22 Ultra running Android 16. A cold start restored 8 read and 2 opened markers, and screen recreation retained native read styling without the pending-media play indicator. Receipt authorization, transport, jobs and sending counters stayed zero during the checks. Both final signed ARM64 variants passed all 20 canonical artifact gates; Clone was not installed. These checks cover the tested incoming photo/video paths and do not establish recipient/server behavior or universal player coverage.

See [Stories and messaging](Stories-and-Messaging) for explicit actions and [Download Center](Download-Center) for saving actually available media.
