# Keep Unsent Messages

Keep Unsent Messages preserves a local copy of received messages when the app observes the sender's unsend event. Open **MyInsta → Unsent Messages** to enable capture. Capture is off by default.

## v27.0.1 development changes

The archive toolbar now says **Unsent messages**. Its information button opens capture/storage explanations, leaving more space for the message list and compact counts. Back, search, filters, storage actions and the All messages/Conversations tabs remain available.

Captured Instagram shares retain available native link and shared-content data. When a saved item contains a valid HTTP or HTTPS link, its content sheet offers an explicit **Open link** action as well as Copy. Opening uses the current account/session and Instagram's native route when available. Displaying a saved item does not open its URL or request remote content.

The content sheet also preserves the original textual native message-type label when it was received, independently of the archive's filter category. Unknown types show their original label, helping identify an unsupported message without silently relabelling it. A sparse later update cannot replace a richer saved link or attachment record with an empty placeholder. Labels already discarded before capture cannot be reconstructed.

These changes preserve captured information; they cannot recover links, message bytes or attachments that were never available locally. A known type label is not proof that its content was captured. New archive layout, link interaction and AMOLED media-viewer changes await Android acceptance for this development checkpoint.

## Conversation and archive

Preserved messages appear in their original conversation with an **Unsent** marker. Tap a copy to open its content in a sheet above the conversation. Closing the sheet or an expanded attachment returns to the same conversation. Local actions include copying text, viewing/saving available attachments and removing the saved copy.

The archive opens in **All messages**. A separate **Conversations** tab groups copies and displays counts. Search and filters narrow results by content, sender, sent date and type. Records show the sender's name, username, available local avatar, content and dates. When the server event does not provide its original timestamp, the date is labelled **Unsend detected**.

Each conversation card has a trash icon for removing its local copies. Holding a card opens **Open conversation** and **Remove saved messages**. Removal asks for confirmation with the conversation name and current saved-message count; cancelling keeps the copies. The conversation list and totals update after removal. These actions reuse the conversation cleanup also available through **Archive storage**.

Images support zoom and pan; local animated images, videos and voice messages have dedicated readers. An attachment that was not captured before unsend is marked unavailable.

## Capture and controls

- Capture messages received or loaded on the device, including available native local-cache content. Enabling the feature does not download all remote history.
- Handle text, photos, videos, voice messages, GIFs, stickers, links and supported shared media. Permanent, replayable and view-once media are distinguished from temporary messages.
- Exclude temporary messages and messages unsent by the account itself.
- Copy available media before unsend. Confirmed unsend cancels pending transfers; the archive does not recover missing content from the network afterward.
- Control inline display, notifications, notification previews and content categories separately. Message content is hidden from notifications by default.
- Keep data isolated by account. Notification entry points verify the foreground account before showing its archive.

Turning capture off stops capture and inline display; existing saved copies remain accessible in the archive. They do not expire automatically. Storage controls remove an item, conversation, multimedia or all data for the active account. An optional limit pauses new media copies without deleting history. Storage totals show saved content and pre-capture separately, excluding shared SQLite overhead.

## Local storage and availability

Saved copies belong to this installation and remain separate from Instagram's server history. They are local archive entries: native server-directed reactions, replies and forwarding are not attached to them. About's settings backup does not export message archives or attachment files.

The app must receive the message content and its corresponding unsend event. Cache eviction, local deletion, expiry or absence from a later sync does not create an unsend record. Unavailable media remains unavailable; the archive does not recover it from the network after unsend.
