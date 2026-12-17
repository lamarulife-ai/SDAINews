# Sid Apps — Security & Privacy Architecture White Paper

**Version:** 1.0 · **Package:** `com.sdai.news` · **Platform:** Android  
**Author:** Sudhir D · **Live Site:** https://lamarulife-ai.github.io/SDAINews/

---

## 1. Executive Summary

**Sid Apps** is a privacy-first, ad-free, zero-account Android super-app that brings together **News & Daily Briefing**, **Live Weather**, **Telugu Calendar & Panchangam (2026–2036)**, **Reminders (Remindr)**, **Know Your Product**, **Sid Music Player**, **Sid Stories**, **Games & Learning**, and **Chat via Bluetooth**.

Unlike conventional super-apps that centralize user profiles and behavioral telemetry on remote servers, Sid Apps runs **no backend server of its own**, collects **no personal data**, and embeds **no analytics or ad SDKs**.

---

## 2. Zero-Data Privacy Model

- **No Accounts or Logins:** Users never create an account, email profile, or cloud identity.
- **No Analytics or Trackers:** Zero third-party tracking, crash-telemetry, or advertising SDKs.
- **On-Device Storage:** Bookmarks, reminders, reading progress, and local music/calendar databases live strictly on-device in app-private storage.
- **Scoped Network Access:**
  - **100% Offline Modules:** Telugu Calendar (2026–2036 SQLite DB), Remindr, Sid Music Player, Sid Stories (151 offline works), Games & Learning, and Chat via Bluetooth require **zero internet**.
  - **Public-Feed Modules:** News, Weather (Open-Meteo, IMD INSAT, Blitzortung.org), and Know Your Product (Open Food Facts + Gemini product-only lookup) fetch public data without sending user identifiers.

---

## 3. Chat via Bluetooth — Cryptographic Architecture

**Chat via Bluetooth** provides offline, peer-to-peer text and emoji rooms over Android Bluetooth RFCOMM—no internet, no cellular data, and no relay servers.

- **Key Exchange:** Ephemeral **ECDH (P-256)** per connection.
- **Key Derivation:** **HKDF** deriving direction-separated **AES-256-GCM** session keys bound to the handshake transcript.
- **MITM Verification:** A **6-digit security code** is displayed on the Members screen so participants can verify out-of-band that no man-in-the-middle is present.
- **Trust Model Transparency:** Encryption is **per-hop** (not end-to-end across multi-peer rooms): the room host relays messages and can read traffic passing through, which is stated plainly in-app.
- **Minimal Attack Surface:** Text and emoji only—no photos, audio, or file transfers, eliminating untrusted-file parsing surfaces.

---

## 4. Verification & Transparency

- **Privacy Policy:** https://lamarulife-ai.github.io/SDAINews/SDAI_Privacy
- **Terms of Use:** https://lamarulife-ai.github.io/SDAINews/SDAI_Terms
- **Contact:** https://lamarulife-ai.github.io/SDAINews/SDAI_Contact
