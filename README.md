# Sid Apps

**Be aware. Stay informed.** — a free, ad-free, privacy-first Android app.
Five things in one place: a global **news feed**, **Know Your Product** (barcode
safety scanner), **Games**, **Sid Stories** (offline reader), and **Chat via
Bluetooth** (offline peer-to-peer chat).

- **Version:** 4.1.0 (versionCode 25)
- **Package:** `com.sdai.news`
- **Publisher:** Sudhir D — independent developer, India
- **Contact:** lamarulife@gmail.com

> This repository hosts the app's **public information pages only** — the
> privacy policy, terms, and publisher contact served at
> [lamarulife-ai.github.io/SDAINews](https://lamarulife-ai.github.io/SDAINews/).
> The application source is not published here.

---

## Published pages

| Page | Link |
|---|---|
| Privacy Policy | https://lamarulife-ai.github.io/SDAINews/SDAI_Privacy |
| Terms of Use | https://lamarulife-ai.github.io/SDAINews/SDAI_Terms |
| Publisher / Contact | https://lamarulife-ai.github.io/SDAINews/SDAI_Contact |

These are the URLs linked from inside the app (home screen ⓘ → Privacy Policy /
Terms of Use / Publisher & contact, and Settings → About & Legal).

---

## Privacy in one line

**Your data never leaves your phone.** No account, no ads, no trackers, and no
server of ours that receives your data. The app reaches the internet only to
pull in public news headlines and product information, and those requests carry
nothing that identifies you. See the [Privacy Policy](https://lamarulife-ai.github.io/SDAINews/SDAI_Privacy)
for the full detail, feature by feature.

---

## What's in 4.1.0 — Chat via Bluetooth

A fifth section: an **offline, peer-to-peer chat** for people in the same room.
No account, no server, no internet — messages travel directly between phones
over Bluetooth.

- **Named rooms with saved history.** One phone hosts and names a room; up to 7
  others join. Re-host or rejoin the same name later and the conversation picks
  up where it left off.
- **Text and emoji only.** Photos, audio and files are deliberately not
  supported — the feature never reads your gallery and writes nothing to your
  storage.
- **Encrypted hop to hop.** Ephemeral ECDH (P-256) per connection, HKDF-derived
  direction-separated AES-256-GCM keys, bound to the handshake transcript. A
  **6-digit security code** on the Members screen lets both people confirm
  nobody is in the middle. This is per-hop, **not** end-to-end: the host relays
  and can read what passes through — stated plainly in the app.
- **Host controls.** Lock the room, view members, remove someone. If the host
  drops, everyone is told rather than silently disconnected.
- **Consent and safety.** A one-time agreement gate recorded on-device, block
  and report, and a one-tap "delete all chat data".

## Earlier releases

- **3.1.1** — renamed to Sid Apps; new Hub home screen; Sid Stories merged in
  (151 offline stories with their own isolated database).
- **2.2.2** — Play Store News & Magazines policy fixes.
- **1.6.0** — reels-style swipe feed, regional editions, Good News / Inspiration.
