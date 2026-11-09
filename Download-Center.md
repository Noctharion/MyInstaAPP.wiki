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

Supported DM media and voice messages use **Download** in the native message action menu. Voice files retain their detected format; they are not renamed to MP3. The visual-message viewer has a separate **Download** icon at the top; holding its content retains the native gesture and never opens the download menu. Downloading requires a currently valid source or the supported validated cache described below; an ID or expired URL alone cannot recover media.

Saving a voice file is separate from [Ghost Mode](Ghost-Mode) controls for listened receipts.

### Protected-media availability in current development

Protected media with an existing native Media payload uses the same Download Center as other media, including its quality choices and configured destination. The bubble action and viewer icon preserve that route before and after local opening. When the native source is absent, the supported cache fallback below can save complete bytes that remain on the device. An ID alone cannot fetch a replacement, and source presence does not guarantee later CDN delivery. Menus and the viewer button do not make a network probe or refresh a source by ID.

Cache checks run on a bounded worker. Full photos require the matching main-image cache bytes, valid dimensions, a successful sampled decode and a complete encoded body; a thumbnail is insufficient. Video cache recovery requires the exact selected progressive source, a known positive total length and committed readable spans with no gaps. The supported nonfragmented MP4 path validates its track metadata and complete sample ranges. It does not claim to decode every frame.

Save rechecks the account, item and source, then validates and publishes the same temporary byte copy. Probes do not mark an item opened, consume it or create a download. Availability updates asynchronously, so an immediately opened menu can omit Save until a check completes. Opening media locally and downloading it remain independent of the [Local reading](Local-Reading) switches.

Once complete cache bytes have been verified, the menu no longer forgets that evidence after 30 seconds. A verified video cache can also remain available after closing its viewer. Save always checks the current bytes again; eviction, a changed source or an account change still prevents export.

DASH/HLS, fragmented MP4, separate adaptive audio/video ranges, partial or unknown-length bodies, unsupported/encrypted sample descriptions and other cache implementations are outside cache recovery. An existing native Media payload can still use the normal Download Center. Keep View-Once Media cannot recreate bytes that are absent. Ordinary message, voice and Reel downloads retain their existing routes. On October 19, S22 Ultra ARM64 UnClone A/B checks confirmed the opened-photo bubble action and top icon in both photo and video viewers opened the original quality sheet. Photo saving reached the configured Pictures/MyInsta destination; an actual video export produced a 1,529,302-byte MP4 with 720 × 1280 video and AAC audio. Holding the viewer content for 1.5 seconds opened no download menu. The existing quality choices were preserved. Both final signed ARM64 variants subsequently passed all 20 canonical artifact gates. The final UnClone installed on the S22 repeated the top-icon/original-Center and native-hold checks, and a fresh video download completed; Android verified the saved AVC/AAC tracks and decoded a 720 × 1280 frame. Clone was not installed. These checks do not establish other-device, Clone or recipient/server acceptance.

## Folders and notifications

Photos and videos default to **Pictures/MyInsta** on Android 11 and later. Android's media collections require separate defaults for audio (**Music/MyInsta**) and Android 10 videos (**Movies/MyInsta**). Photos still use Pictures on Android 10. Select a custom folder with Android's folder picker to keep all supported formats together. Android 9 requires a chosen folder. Username subfolders are optional; existing files are not moved.

The menu contains the advanced toggle, audio-extraction visibility, username subfolders, quick-carousel toggle and download folder. The former history/progress screen and technical storage-information row have been removed.

A foreground notification shows transfer progress and allows cancellation. **Download complete** opens the saved file; **Download failed** includes **Retry**. Terminal notifications remain after the service stops. If notifications or the results channel are disabled, a toast reports the result. The app keeps a bounded internal queue to handle multiple items safely, without a separate history screen. Without a supported validated cache copy, expired links require reopening an available source. Work interrupted by a process restart does not silently resume; reopen the media and download again.

## File name format (v27.0.2)

**Downloads > File name format** builds file names from labels instead of a typed pattern. Tap a label to add it and tap it again to remove it; the numbers show the order and an example name updates as you go. Labels: **username**, **media ID**, **download date**, **posting date** and **type**. At least one label is needed to save. The download date is now one of these labels instead of a separate switch.

## Open in another app (v27.0.2)

The advanced download menu of a video has **Open in another app**, which hands the video to VLC, MX Player or another player installed on the phone without saving it first. **Downloads > Show Open in another app** (on by default) hides the row.

## Quality and implementation limits

Best available currently means the highest pixel resolution among variants exposed by Instagram's media model. This does not compare equal-resolution bitrates, request hidden higher-quality sources, or recreate detail. Available qualities vary by media and account.

Profile photos can also be saved from the [photo viewer](Feed-and-Stories). Downloads require currently available media. Unsupported encrypted-message representations remain unavailable. An expired URL alone is insufficient; the bounded supported cache-export path above requires the actual complete bytes.
