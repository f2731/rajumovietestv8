# WhatsApp authorized document relay

This feature downloads a public HTTPS direct-file link and sends the unchanged file as a WhatsApp **document**. Use it only for files you own or are authorized to share. It does not search movie websites, bypass logins/DRM, or source copyrighted movies.

## Commands (from the bot's linked owner account)

- `!dochelp` — show usage.
- `!senddoc https://host.example/video.mp4` — download and send as a document.
- `!senddoc https://host.example/video.mp4 MyVideo.mp4` — choose the document filename.

Google Drive: the file must be shared as **Anyone with the link**. Use a normal `drive.google.com/file/d/FILE_ID/view` link; the bot converts it to Google's download endpoint. Large Drive files may still show a confirmation/interstitial page; if so, use a provider-issued direct-download URL. Login-only, restricted, password-protected, and HTML landing-page links are not supported.

## Hosting settings

- Node.js: 20.x
- Install: `npm install`
- Start: `npm start` (Node heap capped at 1 GB for the 4 GB host)
- Optional environment variable: `DOC_MAX_MB=1800` (default maximum download size is 1800 MB).

The default cap is intentionally below 2 GB to leave room for protocol overhead and hosting constraints. WhatsApp/ Baileys may impose lower limits, and very large document sends can fail or take a long time. The bot also needs enough free temporary disk space; downloaded temporary files are deleted after sending. A 4 GB RAM / 15 GB disk host is not a guarantee that a 1–2 GB WhatsApp send will succeed.

## Important

The feature only handles a public HTTPS URL that resolves to a public internet address. It rejects private/local network addresses and common HTML/login pages. It does not re-encode media, so the file's original format and quality remain unchanged.
