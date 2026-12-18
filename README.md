# SaferMzansi

Mobile personal-safety application with an Express API. The client supports offline access to local account data and emergency information, while syncing supported records and evidence with the server when connectivity is available.

- [Screenshots](#screenshots)
- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Configuration](#configuration)
- [Install Dependencies](#install-dependencies)
- [Run the Application](#run-the-application)
- [Checks](#checks)
- [Offline Behavior](#offline-behavior)

---

## Screenshots

> **Note:** GitHub strips `<script>` tags, so true JS carousels aren't supported natively in Markdown. Below, each flow uses a **horizontal scroll strip** (with `<details>` drawers so the README stays scannable).

<details open>
<summary><strong>Onboarding & Authentication (4 screens)</strong></summary>
<br>
<div align="center">
  <table>
    <tr>
      <td align="center" width="25%">
        <img src="https://github.com/user-attachments/assets/c17eaa21-da6a-4a65-8203-6b053f19169e" alt="SaferMzansi Splash Screen" width="220" /><br />
        <sub>Splash Screen</sub>
      </td>
      <td align="center" width="25%">
        <img src="https://github.com/user-attachments/assets/4e2995bb-13cb-46d0-a993-f351efffbbb7" alt="Login Screen" width="220" /><br />
        <sub>Login</sub>
      </td>
      <td align="center" width="25%">
        <img src="https://github.com/user-attachments/assets/284a8add-172c-4280-91a1-49d0d977f69f" alt="Forgot Password Screen" width="220" /><br />
        <sub>Forgot Password</sub>
      </td>
      <td align="center" width="25%">
        <img src="https://github.com/user-attachments/assets/eb779a38-8358-4813-b2ef-126d12d44362" alt="Reset Password Screen" width="220" /><br />
        <sub>Reset Password</sub>
      </td>
    </tr>
  </table>
</div>
</details>

<details open>
<summary><strong>Core Safety, Contacts & Support (5 screens)</strong></summary>
<br>
<p align="center">
  <a href="https://github.com/user-attachments/assets/a6735198-b2b6-4f44-bcdc-52fae751a58b"><img src="https://github.com/user-attachments/assets/a6735198-b2b6-4f44-bcdc-52fae751a58b" alt="Home Screen" height="360" /></a>
  <a href="https://github.com/user-attachments/assets/1c7a29e7-c9c3-4a44-b511-0fcf70a38336"><img src="https://github.com/user-attachments/assets/1c7a29e7-c9c3-4a44-b511-0fcf70a38336" alt="View Emergency Contacts Screen" height="360" /></a>
  <a href="https://github.com/user-attachments/assets/b9be9875-d3c0-433a-b353-eb31e9ed7e7e"><img src="https://github.com/user-attachments/assets/b9be9875-d3c0-433a-b353-eb31e9ed7e7e" alt="Add Contact Screen" height="360" /></a>
  <a href="https://github.com/user-attachments/assets/f822c538-6bb0-4616-985f-d561a59ed2cc"><img src="https://github.com/user-attachments/assets/f822c538-6bb0-4616-985f-d561a59ed2cc" alt="View Emergency Contact Details Screen" height="360" /></a>
  <a href="https://github.com/user-attachments/assets/1d5dbbcf-c1d9-40dc-b46e-7239891ddb27"><img src="https://github.com/user-attachments/assets/1d5dbbcf-c1d9-40dc-b46e-7239891ddb27" alt="Delete Emergency Contacts Screen" height="360" /></a>
</p>
<p align="center"><sub>Home · Contacts List · Add Contact · Contact Details · Delete Contact (click any image for full resolution)</sub></p>
</details>

<details>
<summary><strong>Evidence Vault & Recycle Bin (5 screens)</strong></summary>
<br>
<p align="center">
  <a href="https://github.com/user-attachments/assets/4e16c3e7-22f6-4908-bfbc-440cdcc7d227"><img src="https://github.com/user-attachments/assets/4e16c3e7-22f6-4908-bfbc-440cdcc7d227" alt="View All Evidence Screen" height="360" /></a>
  <a href="https://github.com/user-attachments/assets/fc9c84e2-ab68-4966-88f0-398a45ead4db"><img src="https://github.com/user-attachments/assets/fc9c84e2-ab68-4966-88f0-398a45ead4db" alt="View Evidence Details Screen" height="360" /></a>
  <a href="https://github.com/user-attachments/assets/79b7cdeb-f54b-466d-871c-1ac5b8f038d0"><img src="https://github.com/user-attachments/assets/79b7cdeb-f54b-466d-871c-1ac5b8f038d0" alt="Delete Evidence Details Screen" height="360" /></a>
  <a href="https://github.com/user-attachments/assets/e550a87e-f56c-4d8f-8424-f27e589cf7b5"><img src="https://github.com/user-attachments/assets/e550a87e-f56c-4d8f-8424-f27e589cf7b5" alt="View Evidence Recycle Bin Screen" height="360" /></a>
  <a href="https://github.com/user-attachments/assets/270070b9-f7e5-47f2-9783-ac0c1bba1323"><img src="https://github.com/user-attachments/assets/270070b9-f7e5-47f2-9783-ac0c1bba1323" alt="Delete Evidence in Recycle Bin Screen" height="360" /></a>
</p>
<p align="center"><sub>All Evidence · Evidence Details · Delete Evidence · Recycle Bin · Permanent Delete</sub></p>
</details>

<details>
<summary><strong>Profile, Timer & Decoy Configuration (7 screens)</strong></summary>
<br>
<p align="center">
  <a href="https://github.com/user-attachments/assets/9862d356-508a-4582-8e5b-a18c2d0876c4"><img src="https://github.com/user-attachments/assets/9862d356-508a-4582-8e5b-a18c2d0876c4" alt="View Support Services" height="340" /></a>
  <a href="https://github.com/user-attachments/assets/5ef23b4b-ce68-49c9-b701-4dc9ea9ac6b9"><img src="https://github.com/user-attachments/assets/5ef23b4b-ce68-49c9-b701-4dc9ea9ac6b9" alt="Settings Screen" height="340" /></a>
  <a href="https://github.com/user-attachments/assets/e6e3e633-4aa4-4346-88c7-4f0bb100c253"><img src="https://github.com/user-attachments/assets/e6e3e633-4aa4-4346-88c7-4f0bb100c253" alt="View User Profile Screen" height="340" /></a>
  <a href="https://github.com/user-attachments/assets/c86927d6-6837-4c27-8363-515efca62e14"><img src="https://github.com/user-attachments/assets/c86927d6-6837-4c27-8363-515efca62e14" alt="Edit User Profile Screen" height="340" /></a>
  <a href="https://github.com/user-attachments/assets/6a0ea492-67b1-4223-8b80-b1eda745ec48"><img src="https://github.com/user-attachments/assets/6a0ea492-67b1-4223-8b80-b1eda745ec48" alt="Delete User Profile Screen" height="340" /></a>
  <a href="https://github.com/user-attachments/assets/e59a117f-65cd-421d-9e60-8ec01b4caa06"><img src="https://github.com/user-attachments/assets/e59a117f-65cd-421d-9e60-8ec01b4caa06" alt="Emergency Timer Configuration Screen" height="340" /></a>
  <a href="https://github.com/user-attachments/assets/0229009d-4436-4659-b4f0-175f5ac7a8dc"><img src="https://github.com/user-attachments/assets/0229009d-4436-4659-b4f0-175f5ac7a8dc" alt="Decoy Configuration Screen" height="340" /></a>
  <a href="https://github.com/user-attachments/assets/8ac78b1e-37ad-4ae7-865c-f6d5ecfa7c0f"><img src="https://github.com/user-attachments/assets/8ac78b1e-37ad-4ae7-865c-f6d5ecfa7c0f" alt="Update Decoy Configuration Screen" height="340" /></a>
</p>
<p align="center"><sub>Support Services · Settings · View/Edit/Delete Profile · Timer Config · Decoy Config & Update</sub></p>
</details>

<details>
<summary><strong>Legal Modals (2 screens)</strong></summary>
<br>
<div align="center">
  <table>
    <tr>
      <td align="center" width="50%">
        <img src="https://github.com/user-attachments/assets/445a4cd0-1278-424c-96ba-5b3324e7ad11" alt="Privacy Policy Modal" width="260" /><br />
        <sub>Privacy Policy</sub>
      </td>
      <td align="center" width="50%">
        <img src="https://github.com/user-attachments/assets/e24a64ff-8dfb-495b-8c42-95078bd37d51" alt="Terms of Service Modal" width="260" /><br />
        <sub>Terms of Service</sub>
      </td>
    </tr>
  </table>
</div>
</details>

---

## Project Structure

```text
.
├── client/       Expo and React Native mobile application
└── server/       Express API and automated tests
```

Key capabilities: emergency contacts, SOS dispatch, optional location sharing and audio recording, evidence vault (with recycle bin), decoy interface, and nearby support-service lookup.

## Requirements

- Node.js 18+ and npm
- Expo-compatible Android or iOS development environment (for device builds)
- Supabase project (with expected database tables and `EvidenceVault` storage bucket)
- Geoapify API key (for nearby support-service search)
- SMTP credentials (optional; required for email alerts)

## Configuration

### Client (`client/.env`)

```env
EXPO_PUBLIC_API_URL=http://localhost:8080
EXPO_PUBLIC_SUPABASE_URL=[https://your-project.supabase.co](https://your-project.supabase.co)
EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your-supabase-publishable-key
EXPO_PUBLIC_AES_256_SECRET_KEY=your-client-encryption-key
```

> On a physical device, `localhost` points to the device itself—use a LAN/tunnel URL reachable from the device.

### Server (`server/.env`)

```powershell
Copy-Item .\server\.env.example .\server\.env
```

| Variable | Purpose |
| --- | --- |
| `PORT` | API port (default: `8080`) |
| `SUPABASE_URL` | Supabase project URL |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-only service role key (never expose in `client/`) |
| `JWT_SECRET_KEY` | Secret for signing authentication tokens |
| `GEOAPIFY_API_KEY` | Nearby support-service search |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` | SMTP credentials for email alerts |
| `FROM_NAME`, `FROM_EMAIL` | Sender identity for email alerts |

Keep `.env` files out of source control. The client should only use the Supabase publishable key.

## Install Dependencies

Run in separate terminals:

```powershell
Set-Location .\server; npm install
```

```powershell
Set-Location .\client; npm install
```

## Run the Application

| Target | Command | Notes |
| --- | --- | --- |
| API (watch mode) | `Set-Location .\server; npm run dev` | Recommended for local development |
| API (production) | `Set-Location .\server; npm start` | Without file watcher |
| Expo dev server | `Set-Location .\client; npm start` | QR / Metro bundler |
| Android native | `Set-Location .\client; npm run android` | Requires native build setup |
| iOS native | `Set-Location .\client; npm run ios` | Requires macOS / Xcode setup |

## Checks

```powershell
# Server
Set-Location .\server; npm test; npm run lint

# Client
Set-Location .\client; npm run lint
```

## Offline Behavior

- **Local storage:** Account data and evidence metadata persist in SQLite; evidence files are cached on-device.
- **Sync:** Queued mutations sync automatically once connectivity returns.
- **Online-only:** Email alert delivery, nearby support-service lookups, and cloud evidence uploads require network access.
