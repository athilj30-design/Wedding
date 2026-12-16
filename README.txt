ATHIRA & HARI — WEDDING INVITATION WEBSITE

FILES
- index.html: page structure and social sharing metadata
- styles.css: colours, typography, layout and animations
- script.js: invitation interactions, countdown, music, scratch reveal and sharing
- config.js: EDITABLE wedding details and asset paths
- assets/: your two uploaded photos and uploaded music clip

EDITING
Open config.js in any text editor and update the values in window.WEDDING.
To replace a photo or music file, place the new file in assets/ and update the matching path in config.js.
The wedding dateISO must be ISO 8601 with timezone. Example: 2026-12-22T11:55:00+05:30.

PREVIEW
For best results, upload the complete folder to a static website host (GitHub Pages, Netlify, etc.) and open its public URL. You can also preview locally by opening index.html, although some browsers restrict local audio playback.

WHATSAPP SHARING
The page includes Open Graph title, description and image metadata. For WhatsApp's rich preview, deploy the site to a public HTTPS URL; social crawlers need to access the page and image. After changing the preview image or text, WhatsApp may cache the old preview for a while.

MUSIC
The uploaded 33-second MP3 is included and loops. It begins after the visitor taps the invitation cover, as required by iPhone and Android browser autoplay policies.
