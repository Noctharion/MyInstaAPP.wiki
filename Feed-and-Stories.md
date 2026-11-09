# Feed and profiles

The settings home separates **Feed and profiles** from **Stories**. Most toggles default off. Reopen content after changing playback or photo quality, because loaded media can retain its previous state.

| Control | Behavior |
| --- | --- |
| Disable video autoplay | Feed videos wait for the native Play button; playback and sound remain under Instagram's controls |
| Higher quality photos | Requests larger available viewing variants without upscaling files or changing download quality |
| Select and copy text | Opens a read-only text sheet with selection handles, Copy selection and Copy all |
| Profile relationship indicator | Shows the loaded relationship in a label and header icon |
| Profile photo viewer | Hold a profile photo to open zoom, Save photo and Reset zoom |
| Compact bottom navigation | Reduces synthetic bottom padding while retaining real system/keyboard insets |

## Like animations (v27.0.2)

**Feed > Likes > Change the like animation** changes the heart that plays when you double-tap a post: Instagram's own, MyInsta's animations or Instagram's Rings creator animations. **Import** adds your own animated WebP or GIF, which then appears in the picker as a custom animation. The picker opens taller so every animation is visible. Imported files stay on the phone.

## Selecting text

- **Posts and Reels:** choose **Select text** in the native media menu for the full supplied caption.
- **Comments and replies:** hold the comment. **Comment options** returns to Instagram's original actions.
- **Profiles:** hold the biography or choose **Select bio** in the native profile options menu. Names are not added.
- **Supported plain-text DMs:** the native Copy action opens selection when this option is enabled.

Hold a word, adjust the selection handles, and choose **Copy selection**. Copy all copies the entire displayed text. Unicode and line breaks are preserved. The reader does not open the keyboard, perform OCR or recover text embedded in an image/video.

## Profile and highlight photos

The viewer opens on a long press; ordinary profile-photo taps retain Instagram's action. Pinch or double-tap to zoom, pan while enlarged, and use Reset zoom or Close. A retry action appears if loading fails.

The viewer uses the largest supplied image it can resolve. Display decoding is bounded, while Save photo downloads the selected original file through [Download Center](Download-Center), using your folder and notification choices. Highlight covers use the same viewer; if only a thumbnail is supplied, it explains that limitation. Enlarging a thumbnail cannot create missing detail.

## Relationship states

| Label | Meaning |
| --- | --- |
| You don't follow each other | Neither direction is present in the loaded data |
| Follows you | Incoming following |
| You follow this account | Outgoing following |
| You follow each other | Mutual following |

The label is separate from the account's name and biography. Tap the header icon to repeat it. The indicator is hidden on your own profile and when incoming relationship data is unknown. It uses currently loaded Instagram data; it does not fetch follower lists or track relationship history.

Story sound, automatic advance, loops, timestamps, ring size and highlight choices are described in [Stories and messaging](Stories-and-Messaging). [Appearance](Personalization) contains navigation order and selective recommendation controls.
