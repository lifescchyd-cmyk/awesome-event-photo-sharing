# Corporate Events, High-Volume Uploads & Live Photo Walls

Collecting photos at a 50–300 person corporate offsite, annual conference, or company holiday party has very different failure modes than a backyard birthday. Attendees will not install a heavy app or create an account, dozens of people upload simultaneously during a keynote or award toast, and anything projected onto a 20-foot venue screen needs moderation.

This guide covers the technical and operational checklist for running a smooth [corporate event photo sharing](https://sync.camera/for/corporate-event) setup and [live photo slideshow](https://sync.camera/features/live-photo-wall).

---

## 1. Handling High-Volume Simultaneous Uploads (50–300+ Guests)

Upload spikes happen at predictable moments: right after a CEO toast, during a team trivia round, or at the end of a breakout workshop.

### What Causes Platforms to Stall Under Load
1. **Synchronous image processing on the upload request:** If the server resizes, filters, or transcodes HEIC images inline before responding `200 OK`, mobile clients time out under burst load.
2. **Direct browser upload retries on flaky conference Wi-Fi:** Convention centers routinely throttle upload bandwidth per client; browser tabs lose unsent files when attendees lock their phones.
3. **Full-resolution HEIC/RAW thumbnails in the live feed:** Loading uncompressed 8–12 MB originals directly into a guest gallery grid melts the venue Wi-Fi when 150 people open the gallery at once.

### What to Look For in a Platform
- **Direct-to-object-storage presigned uploads** (R2/S3/GCS) so media uploads bypass application servers.
- **Separate thumbnail + web-safe rendition pipelines** (e.g., 400px grid thumbs + upright JPEG web renditions while preserving full-resolution originals for host export).
- **On-device offline queueing** so shots captured in an elevator, basement ballroom, or congested hall upload silently in the background once connectivity returns.
- **No-account guest onboarding** (QR code → App Clip / mobile browser) so attendees join in under 5 seconds without SSO or email verification friction.

---

## 2. Live Photo Wall Setup (Venue TVs & Projectors)

A live photo wall turns guest candids into ambient entertainment during cocktail hours, dinners, and expo breaks—and visibly increases photo participation because people love seeing their team appear on screen.

### Hardware & Display Checklist
- **Display device:** Any laptop, Mac mini, or Chromebox connected to the venue HDMI/SDI input running a full-screen browser window (`F11` / full-screen Chrome or Safari). Avoid relying on built-in Smart TV browsers, which often stall on animations or drop WebSocket connections after 20 minutes.
- **Dedicated network drop:** Put the wall display laptop on **hardwired Ethernet** (or the AV team's private SSID), never the congested public attendee Wi-Fi.
- **Disable sleep & notifications:** Turn off screensaver, auto-sleep, OS updates, Slack, and desktop notifications on the display laptop before doors open.
- **QR overlay on the screen:** Keep the event's join QR code visible in a corner of the live wall so anyone looking up at the TV can scan and add their own shots immediately.

### Moderation Before the Big Screen
At corporate, university, or public events, **never project an unmoderated live feed directly onto a main stage screen.** Look for two layers of protection:
1. **Automated screening (holding queue):** Vision-based NSFW screening plus blur/over-exposure checks (for example, [SYNC's Live Wall](https://sync.camera/features/live-photo-wall) holds wall-eligible shots ~2–5 seconds for automated vision + quality screening before clearing them to the TV, while keeping non-NSFW shots visible in the album).
2. **Human kill switch / review queue:** Designate one comms or event-ops person with a tablet/laptop open to the moderation dashboard to remove off-brand photos or pause the wall during formal executive remarks.

---

## 3. Privacy, Access Control & Attendee Consent

Corporate teams frequently run into legal/comms questions around internal confidentiality (whiteboards, unreleased product slides, badge lanyards) and attendee opt-outs.

- **Separate internal vs. public albums:** Never mix executive offsites or confidential roadmap workshops into a public social hashtag. Use a closed, event-scoped album (see [Delayed Reveals & Private Albums](delayed-reveal-and-private-albums.md)).
- **Post clear venue photo notices:** Place a concise notice at registration desks and on the event schedule letting attendees know candid event photos are being collected and how to opt out (e.g., a colored lanyard sticker or emailing the organizer). See [Event Photo Consent & Notice Template](../templates/event-photo-consent-notice.md).
- **Schedule the reveal intentionally:** For company holiday parties and awards nights, consider pairing a moderated Live Wall during cocktail hour with an after-event album release the next morning once comms has done a 5-minute sweep.
- **Keep people engaged between sessions:** Pairing photo challenges with quick team icebreakers boosts uploads—see [10 Easy Office Party Games](https://sync.camera/blog/office-party-games-10-easy-ideas-that-work-for-any-team) and the editable [Event Run-of-Show CSV](../templates/event-run-of-show.csv).
