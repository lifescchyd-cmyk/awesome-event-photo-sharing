# Delayed Reveals & Private Event Albums

Two questions come up constantly when hosts evaluate [private photo sharing apps](https://sync.camera/features/private-photo-sharing) for weddings, corporate retreats, engagement parties, and family vacations:

1. **Can I delay when photos become visible to guests?**
2. **How do I keep an event album closed to outsiders—and separate different phases or groups?**

This guide breaks down how reveal timing and access controls actually work across platforms, plus the common privacy pitfalls of using everyday cloud storage for events.

---

## 1. How Delayed Photo Reveals Work

A **delayed reveal** lets guests shoot and upload freely during the event while keeping the shared gallery locked until a scheduled unlock time.

### The Three Standard Reveal Modes

| Mode | When Guests See Photos | Best Used For |
|---|---|---|
| **Live / During event** | Immediately as photos land in the album | Conferences, sports tournaments, birthday parties, and any event running a [Live Photo Wall](https://sync.camera/features/live-photo-wall) |
| **After the event ends** | Unlocks automatically when the event's scheduled end time passes | Receptions, house parties, and dinner events where you want guests off their screens browsing photos during the party |
| **Additional delay (e.g. next morning)** | Unlocks a set number of hours after the event ends (e.g., 10 AM the next day) | Weddings, New Year's Eve, bachelorette weekends, and milestone trips—recreates the anticipation of getting a disposable film roll developed |

### Why Hosts Choose Delayed Reveals
- **Keeps people present:** Guests snap a candid moment and put their phones back away instead of scrolling a live feed at dinner tables.
- **Creates a shared post-event moment:** Unlocking the full album at brunch the next morning gives everyone a reason to relive the night together.
- **Gives the host a review window:** On platforms with host deletion/moderation, a delay gives you time to remove blurry, duplicate, or unflattering shots before the full guest list sees the gallery.

---

## 2. Access Control Models: Closed Albums vs. Public Links

Not every "private" album is private in the same way. When comparing platforms, check which access model they actually enforce:

### Model A: Event-Scoped Membership + Row-Level Access
- Guests join a specific event using an invite code or QR link (anonymously or with an account), and the backend enforces that only participants of that event can view or upload to it.
- Separate post-event read-only share links (if enabled by the host) use unguessable tokens and can be toggled with host controls (e.g., hiding uploader names, disabling downloads, or closing uploads after the event).
- Example: [SYNC's private photo sharing architecture](https://sync.camera/features/private-photo-sharing) uses event-scoped storage buckets and per-event row-level security, with no ads and no cross-event sharing.

### Model B: Unlisted ("Anyone With the Link") URLs
- Common across browser uploaders and standard Google Photos / iCloud shared links.
- Anyone who forwards the URL or screenshots the QR code can open the gallery (unless you add a PIN/password or expire the upload window).
- **Mitigation:** Look for platforms that let you close uploads after the event, set an expiry date, or ban disruptive uploaders.

### Model C: Account-Gated Cloud Folders
- Google Photos, Google Drive, and Nextcloud can restrict albums strictly to named email addresses.
- Strongest control for very small groups (e.g., an immediate family vacation), but impractical for 80–200 event guests because collecting everyone's exact Google/Apple email in advance guarantees low participation.

---

## 3. Splitting One Event Into Sub-Albums (Phases & Guest Groups)

Large weddings and multi-day retreats rarely have a single audience for every photo:
- **Wedding weekend:** Rehearsal dinner (close family & bridal party only) → Ceremony → Reception → After-party.
- **Corporate retreat:** Executive dinner → All-hands keynote → Breakout teams → Evening social.
- **Family reunion:** Whole-family group shots → Individual family branches / kids' activities.

### How to Structure Multi-Phase Albums Cleanly
1. **Use per-phase sub-albums ("Moments")** if your platform supports them (e.g., [SYNC](https://sync.camera/) lets a single event contain multiple Moments, each with its own QR code, shot limit, and reveal timing).
2. **Use separate QR cards per room/phase** so rehearsal-dinner guests only scan the rehearsal QR, while reception tables carry the reception QR.
3. **Keep private phases off the live venue wall**—route only the main reception or general-session album to the projector.

---

## 4. Common Privacy Pitfalls With General Cloud Apps

If you're tempted to just drop a Google Photos or iCloud link on your wedding tables, watch out for four recurring issues:
1. **Exposed account metadata:** Guests contributing to a Google Photos album reveal their Google account display name and profile photo to every other guest.
2. **Accidental over-sharing:** Guests who click "Join" on a cloud album sometimes assume their personal backup is separate, or conversely accidentally share private camera-roll albums when fumbling with sharing settings.
3. **Link forwarding without upload cutoff:** Standard shared albums stay open indefinitely unless you manually lock "Collaborate" after the event.
4. **Cross-platform friction:** Mixing Apple iCloud Shared Albums with Android guests—or Google Photos with iPhone-only relatives—causes people to fall back to compressed WhatsApp/MMS group chats.

For a deeper look at cloud vs. dedicated album tradeoffs, see [How to Pick a Shared Photo Album App That Stays Private](https://sync.camera/blog/the-best-shared-photo-album-app-share-memories-without-losing-control-of-them) and [What Is a Digital Album?](https://sync.camera/blog/what-is-a-digital-album).
