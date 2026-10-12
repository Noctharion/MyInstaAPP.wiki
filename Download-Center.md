# Download Center

## Simple and advanced downloads

Choose **Download** in Instagram's existing options menu. There is no extra chooser between Instagram and MyInsta actions.

**Advanced download menu** defaults to **off**: a single photo, video, story or supported voice message downloads directly using its best available variant. Videos include their existing sound.

Turn the advanced menu **on** to choose before saving. A native sheet supports light and dark themes, outline icons, selected cards and one **Download** button. Videos in Stories, Reels, posts and Direct offer **First frame** and **Audio only** alongside the complete video. Stories retain **Photo only** when Instagram supplies an image. The quality selector belongs to the selected content. Switching quality never changes a photo into a video or cancels extraction, and switching content preserves each choice's quality within that sheet.

**First frame** saves a JPEG from the first decoded frame of the selected video, respecting its orientation. It does not use the cover image. **Photo only** saves the supplied Story image, which can be a cover rather than the original photograph. With a photo-and-music Story delivered as a video, these two images can look alike. Baked-in overlays cannot be removed.

**Show audio extraction** defaults to **on** and controls the **Audio only** choice for videos. It never creates an extra download automatically and does not disable voice-message downloads. Extraction copies the video's audio track into an M4A container without re-encoding. Missing audio and an undecodable first frame produce specific errors.

## Comment photos and GIFs

**Download Center → Download comment media** is independent and defaults off. When enabled, long-press a supported photo or GIF comment under a post or Reel and choose **Download media** in the native menu. Text with a photo, photo-only comments and supported GIF models share this action. The action is available when the installed build supports it.

The action uses the existing download folders, queue and result notifications. With advanced downloads off, it saves the best available supported media directly. Advanced mode exposes available qualities/formats; GIF, animated WebP or MP4 choices keep their animation when Instagram supplies them. It does not convert a static image into animation or recover an expired URL. Original moderation, reaction and reply actions remain available.

## Carousels

- **Quick carousel download on:** target the item currently visible in Instagram. With advanced mode off, save it directly; with advanced mode on, choose its content and quality first.
- **Quick carousel download off:** select one or several items, or use **Select all**. The current item is highlighted. Advanced mode adds content and quality selection for each checked video.
- If a menu does not provide a valid current position, show the picker instead of guessing.

## Messages

Supported DM media and voice messages use **Download** in the native message action menu. Voice files retain their detected format; they are not renamed to MP3. The visual-message viewer also has a download long press. This requires currently available media and cannot recover expired media.

Saving a voice file is separate from [Ghost Mode](Ghost-Mode) controls for listened receipts.

## Folders and notifications

Photos and videos default to **Pictures/MyInsta** on Android 11 and later. Android's media collections require separate defaults for audio (**Music/MyInsta**) and Android 10 videos (**Movies/MyInsta**). Photos still use Pictures on Android 10. Select a custom folder with Android's folder picker to keep all supported formats together. Android 9 requires a chosen folder. Username subfolders are optional; existing files are not moved.

The menu contains the advanced toggle, audio-extraction visibility, username subfolders, quick-carousel toggle and download folder. The former history/progress screen and technical storage-information row have been removed.

A foreground notification shows transfer progress and allows cancellation. **Download complete** opens the saved file; **Download failed** includes **Retry**. Terminal notifications remain after the service stops. If notifications or the results channel are disabled, a toast reports the result. The app keeps a bounded internal queue to handle multiple items safely, without a separate history screen. Expired links require reopening the source media. Work interrupted by a process restart does not silently resume; reopen the media and download again.

## Quality and implementation limits

Best available currently means the highest pixel resolution among variants exposed by Instagram's media model. This does not compare equal-resolution bitrates, request hidden higher-quality sources, or recreate detail. Available qualities vary by media and account.

Profile photos can also be saved from the [photo viewer](Feed-and-Stories). Downloads require currently available media. Unsupported encrypted-message representations and expired URLs cannot be recovered by this feature.
