# Reel

Give it an event or a title, pick Arabic or English → it looks the facts up (Gemini + Google Search), writes an editable ~30–60 second script,
records the voice (Gemini TTS or Azure), and makes a 1080×1920 YouTube Short (H.264 + AAC) on the device.

- No intro: the video starts with the story.
- Every scene gets its own generated background (8 styles × palettes), timed captions, optional big key word, and a soft transition sound.
- Backgrounds are drawn in code, or free-licence photos (CC0, public domain, CC BY from Openverse/Wikimedia Commons) when a scene has a fitting one; you can swap or drop each photo in the review, and the credits are added to the description automatically.
- No other creators' videos, no news photos, no copyrighted music: the background music is generated fresh for every video.
- Safety checks before you render: advertiser-friendliness, sensitive topics, whether the facts were confirmed by sources, repeats, daily pace.
- History keeps every video with its title and description, to share or make again with a new look (the voice is cached).
- Saves to Movies/Reel. Rendering runs only when you tap the button; nothing runs in the background.

APK: built by GitHub Actions on every push (Actions → latest run → Reel-apk).
