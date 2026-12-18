<div align="center">

# SaferMzansi

**Offline-first personal-safety mobile app & Express API**

Local SQLite access for account data and emergency info, with automatic sync, encrypted evidence handling, and server-backed dispatch when online.

[![Expo / React Native](https://img.shields.io/badge/Client-Expo%20%26%20React%20Native-111827?style=flat-square)](#project-structure)
[![Express API](https://img.shields.io/badge/API-Node.js%20%26%20Express-111827?style=flat-square)](#project-structure)
[![Supabase](https://img.shields.io/badge/Backend-Supabase-111827?style=flat-square)](#requirements)
[![Node 18+](https://img.shields.io/badge/Runtime-Node%2018%2B-111827?style=flat-square)](#requirements)

[Screenshots](#screenshots) · [Structure](#project-structure) · [Setup](#configuration) · [Run](#run-the-application) · [Offline](#offline-behavior)

</div>

---

## Screenshots

> GitHub strips scripts, so true JS carousels aren't supported natively in Markdown. Each flow below uses a compact **horizontal strip** inside a collapsible `<details>` drawer—click any screenshot to open full resolution. If **Delete Profile** still fails to render, verify `6a0ea492-67b1-4223-8b80-b1eda745ec48` in an incognito tab or re-upload it to `docs/screenshots/delete-profile.png`.

<details open>
<summary><strong>Onboarding &amp; Authentication</strong> · 4 screens</summary>
<br>

| Splash | Login | Forgot Password | Reset Password |
| :---: | :---: | :---: | :---: |
| <a href="https://github.com/user-attachments/assets/c17eaa21-da6a-4a65-8203-6b053f19169e"><img src="https://github.com/user-attachments/assets/c17eaa21-da6a-4a65-8203-6b053f19169e" alt="SaferMzansi Splash Screen" height="300" /></a> | <a href="https://github.com/user-attachments/assets/4e2995bb-13cb-46d0-a993-f351efffbbb7"><img src="https://github.com/user-attachments/assets/4e2995bb-13cb-46d0-a993-f351efffbbb7" alt="Login Screen" height="300" /></a> | <a href="https://github.com/user-attachments/assets/284a8add-172c-4280-91a1-49d0d977f69f"><img src="https://github.com/user-attachments/assets/284a8add-172c-4280-91a1-49d0d977f69f" alt="Forgot Password Screen" height="300" /></a> | <a href="https://github.com/user-attachments/assets/eb779a38-8358-4813-b2ef-126d12d44362"><img src="https://github.com/user-attachments/assets/eb779a38-8358-4813-b2ef-126d12d44362" alt="Reset Password Screen" height="300" /></a> |

</details>

<details open>
<summary><strong>Core Safety &amp; Emergency Contacts</strong> · 5 screens</summary>
<br>

| Home | Contacts | Add Contact | Contact Details | Delete Contact |
| :---: | :---: | :---: | :---: | :---: |
| <a href="https://github.com/user-attachments/assets/a6735198-b2b6-4f44-bcdc-52fae751a58b"><img src="https://github.com/user-attachments/assets/a6735198-b2b6-4f44-bcdc-52fae751a58b" alt="Home Screen" height="280" /></a> | <a href="https://github.com/user-attachments/assets/1c7a29e7-c9c3-4a44-b511-0fcf70a38336"><img src="https://github.com/user-attachments/assets/1c7a29e7-c9c3-4a44-b511-0fcf70a38336" alt="View Emergency Contacts Screen" height="280" /></a> | <a href="https://github.com/user-attachments/assets/b9be9875-d3c0-433a-b353-eb31e9ed7e7e"><img src="https://github.com/user-attachments/assets/b9be9875-d3c0-433a-b353-eb31e9ed7e7e" alt="Add Contact Screen" height="280" /></a> | <a href="https://github.com/user-attachments/assets/f822c538-6bb0-4616-985f-d561a59ed2cc"><img src="https://github.com/user-attachments/assets/f822c538-6bb0-4616-985f-d561a59ed2cc" alt="View Emergency Contact Details Screen" height="280" /></a> | <a href="https://github.com/user-attachments/assets/1d5dbbcf-c1d9-40dc-b46e-7239891ddb27"><img src="https://github.com/user-attachments/assets/1d5dbbcf-c1d9-40dc-b46e-7239891ddb27" alt="Delete Emergency Contacts Screen" height="280" /></a> |

</details>

<details>
<summary><strong>Evidence Vault &amp; Recycle Bin</strong> · 5 screens</summary>
<br>

| All Evidence | Details | Delete | Recycle Bin | Purge |
| :---: | :---: | :---: | :---: | :---: |
| <a href="https://github.com/user-attachments/assets/4e16c3e7-22f6-4908-bfbc-440cdcc7d227"><img src="https://github.com/user-attachments/assets/4e16c3e7-22f6-4908-bfbc-440cdcc7d227" alt="View All Evidence Screen" height="280" /></a> | <a href="https://github.com/user-attachments/assets/fc9c84e2-ab68-4966-88f0-398a45ead4db"><img src="https://github.com/user-attachments/assets/fc9c84e2-ab68-4966-88f0-398a45ead4db" alt="View Evidence Details Screen" height="280" /></a> | <a href="https://github.com/user-attachments/assets/79b7cdeb-f54b-466d-871c-1ac5b8f038d0"><img src="https://github.com/user-attachments/assets/79b7cdeb-f54b-466d-871c-1ac5b8f038d0" alt="Delete Evidence Details Screen" height="280" /></a> | <a href="https://github.com/user-attachments/assets/e550a87e-f56c-4d8f-8424-f27e589cf7b5"><img src="https://github.com/user-attachments/assets/e550a87e-f56c-4d8f-8424-f27e589cf7b5" alt="View Evidence Recycle Bin Screen" height="280" /></a> | <a href="https://github.com/user-attachments/assets/270070b9-f7e5-47f2-9783-ac0c1bba1323"><img src="https://github.com/user-attachments/assets/270070b9-f7e5-47f2-9783-ac0c1bba1323" alt="Delete Evidence in Recycle Bin Screen" height="280" /></a> |

</details>

<details>
<summary><strong>Support, Profile, Timer &amp; Decoy</strong> · 8 screens</summary>
<br>

| Support | Settings | Profile | Edit Profile |
| :---: | :---: | :---: | :---: |
| <a href="https://github.com/user-attachments/assets/9862d356-508a-4582-8e5b-a18c2d0876c4"><img src="https://github.com/user-attachments/assets/9862d356-508a-4582-8e5b-a18c2d0876c4" alt="View Support Services" height="240" /></a> | <a href="https://github.com/user-attachments/assets/5ef23b4b-ce68-49c9-b701-4dc9ea9ac6b9"><img src="https://github.com/user-attachments/assets/5ef23b4b-ce68-49c9-b701-4dc9ea9ac6b9" alt="Settings Screen" height="240" /></a> | <a href="https://github.com/user-attachments/assets/e6e3e633-4aa4-4346-88c7-4f0bb100c253"><img src="https://github.com/user-attachments/assets/e6e3e633-4aa4-4346-88c7-4f0bb100c253" alt="View User Profile Screen" height="240" /></a> | <a href="https://github.com/user-attachments/assets/c86927d6-6837-4c27-8363-515efca62e14"><img src="https://github.com/user-attachments/assets/c86927d6-6837-4c27-8363-515efca62e14" alt="Edit User Profile Screen" height="240" /></a> |

| Delete Profile | Timer | Decoy | Update Decoy |
| :---: | :---: | :---: | :---: |
| <a href="https://github.com/user-attachments/assets/6a0ea492-67b1-4223-8b80-b1eda745ec48?v=2"><img src="https://github.com/user-attachments/assets/6a0ea492-67b1-4223-8b80-b1eda745ec48?v=2" alt="Delete User Profile Screen" height="240" /></a> | <a href="https://github.com/user-attachments/assets/e59a117f-65cd-421d-9e60-8ec01b4caa06"><img src="https://github.com/user-attachments/assets/e59a117f-65cd-421d-9e60-8ec01b4caa06" alt="Emergency Timer Configuration Screen" height="240" /></a> | <a href="https://github.com/user-attachments/assets/0229009d-4436-4659-b4f0-175f5ac7a8dc"><img src="https://github.com/user-attachments/assets/0229009d-4436-4659-b4f0-175f5ac7a8dc" alt="Decoy Configuration Screen" height="240" /></a> | <a href="https://github.com/user-attachments/assets/8ac78b1e-37ad-4ae7-865c-f6d5ecfa7c0f"><img src="https://github.com/user-attachments/assets/8ac78b1e-37ad-4ae7-865c-f6d5ecfa7c0f" alt="Update Decoy Configuration Screen" height="240" /></a> |

</details>

<details>
<summary><strong>Legal Modals</strong> · 2 screens</summary>
<br>

| Privacy Policy | Terms of Service |
| :---: | :---: |
| <a href="https://github.com/user-attachments/assets/445a4cd0-1278-424c-96ba-5b3324e7ad11"><img src="https://github.com/user-attachments/assets/445a4cd0-1278-424c-96ba-5b3324e7ad11" alt="Privacy Policy Modal" height="300" /></a> | <a href="https://github.com/user-attachments/assets/e24a64ff-8dfb-495b-8c42-95078bd37d51"><img src="https://github.com/user-attachments/assets/e24a64ff-8dfb-495b-8c42-95078bd37d51" alt="Terms of Service Modal" height="300" /></a> |

</details>

---

## Project Structure

```text
.
├── client/       Expo & React Native mobile client (SQLite cache, decoy UI, timer)
└── server/       Express API, auth, sync endpoints & automated tests
```

**Core capabilities:** Emergency contacts · SOS dispatch · Optional location sharing & audio capture · Evidence vault with recycle bin · Configurable decoy mode · Geoapify support-service lookup.

## Requirements

- **Runtime:** Node.js 18+ and npm
- **Mobile:** Expo-compatible Android or iOS build environment (for physical/emulator native runs)
- **Backend:** Supabase project with expected tables and the `EvidenceVault` storage bucket
- **Integrations:** Geoapify API key (support lookup); SMTP credentials (optional, for email alerts)

## Configuration

> **Security boundary:** Keep `.env` files out of Git. Never place `SUPABASE_SERVICE_ROLE_KEY` inside `client/`; the client only uses the publishable key.

### 1. Client (`client/.env`)

```env
EXPO_PUBLIC_API_URL=http://localhost:8080
EXPO_PUBLIC_SUPABASE_URL=[https://your-project.supabase.co](https://your-project.supabase.co)
EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your-supabase-publishable-key
EXPO_PUBLIC_AES_256_SECRET_KEY=your-client-encryption-key
```

Physical devices cannot resolve `localhost` back to your workstation—use a LAN IP or tunnel URL reachable from the phone.

### 2. Server (`server/.env`)

```powershell
Copy-Item .\server\.env.example .\server\.env
```

| Variable | Purpose |
| --- | --- |
| `PORT` | API listen port (default: `8080`) |
| `SUPABASE_URL` | Supabase project URL |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-only service role key |
| `JWT_SECRET_KEY` | Signing secret for auth tokens |
| `GEOAPIFY_API_KEY` | Nearby support-service lookup |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` | Mail transport for emergency email alerts |
| `FROM_NAME`, `FROM_EMAIL` | Alert sender identity |

## Install Dependencies

```powershell
# Terminal 1 — API
Set-Location .\server; npm install

# Terminal 2 — Mobile client
Set-Location .\client; npm install
```

## Run the Application

| Target | Command | Notes |
| --- | --- | --- |
| API (dev) | `Set-Location .\server; npm run dev` | Watch mode for local iteration |
| API (prod) | `Set-Location .\server; npm start` | Standard Node entry |
| Expo bundler | `Set-Location .\client; npm start` | QR / dev-client launcher |
| Android | `Set-Location .\client; npm run android` | Requires native Android setup |
| iOS | `Set-Location .\client; npm run ios` | Requires macOS &amp; Xcode |

## Checks

```powershell
# Server tests & lint
Set-Location .\server; npm test; npm run lint

# Client lint
Set-Location .\client; npm run lint
```

## Offline Behavior

| Layer | Behavior |
| --- | --- |
| **Local storage** | Account records and evidence metadata persist in SQLite; media files are cached locally. |
| **Queue &amp; sync** | Pending mutations replay once network connectivity is restored. |
| **Requires network** | Email alerts, Geoapify support lookups, and cloud `EvidenceVault` uploads. |
