<div align="center">

# 📚 Yogganga

**Your manga. Your server. Your phone.**

A small server follows your series and downloads new chapters from MangaDex. An app for your phone reads them, online or off.

[![Android APK](https://github.com/SergioJuniorCE/Yogganga/actions/workflows/android-apk.yml/badge.svg)](https://github.com/SergioJuniorCE/Yogganga/actions/workflows/android-apk.yml)
[![Get the APK](https://img.shields.io/badge/download-Android%20APK-ff6740)](https://github.com/SergioJuniorCE/Yogganga/releases/tag/nightly)
![Node 24+](https://img.shields.io/badge/Node-24%2B-5FA04E?logo=nodedotjs&logoColor=white)
![Expo](https://img.shields.io/badge/app-Expo-17191d?logo=expo&logoColor=white)

</div>

## Why it slaps

- **New chapters just show up.** Follow a series and the server checks for new chapters every 6 hours.
- **Picks up where you stopped.** Reading progress is saved per person.
- **Reads offline.** Keep chapters on your phone.
- **Good for friends.** Everyone has their own account and library, and each chapter is downloaded once.
- **Stays private.** Reach it over Tailscale without opening it to the internet.
- **Little to set up.** Node's built-in SQLite, with no build step for the server.

**Want to read?** Go to [Read on your phone with Tailscale](#read-on-your-phone-with-tailscale). **Want to hack on it?** Go to [Quick start](#quick-start).

## How it fits together

```
MangaDex API
     │
     ▼
server/  Node 24+, Hono, node:sqlite
  ├─ accounts + sessions
  ├─ per-user follows and reading progress
  ├─ background poller → download queue
  └─ data/files/<mangaId>/<chapterId>/001.jpg
     │
     ▼
app/  Expo + React Native (iOS / Android)
  ├─ library + continue reading
  ├─ browse MangaDex
  ├─ vertical reader with resume
  └─ offline chapter cache on the device
```

This is a pnpm workspace driven by Turborepo. There are two packages:
`@yogganga/server` and `@yogganga/app`.

## Quick start

```bash
pnpm install

cp server/.env.example server/.env
# set MANGA_INVITE_CODE in server/.env

pnpm dev
```

`pnpm dev` runs the API in watch mode and Metro side by side. To run them
separately:

```bash
pnpm dev:server
pnpm dev:app
```

Node 24+ is required: the server uses the built-in SQLite driver and runs
TypeScript directly, so there is no build step and no native dependency.

## Server

Listens on `0.0.0.0:8787` and writes to `server/data/`.

| Variable | Default | Purpose |
| --- | --- | --- |
| `PORT` | `8787` | HTTP port |
| `DATA_DIR` | `./data` | SQLite database + downloaded pages |
| `MANGA_INVITE_CODE` | unset | Required for friends to create accounts |
| `POLL_HOURS` | `6` | How often followed series are checked |
| `LANGUAGES` | `en` | Comma-separated translated languages |
| `QUALITY` | `data` | `data` or `data-saver` |
| `DOWNLOAD_CONCURRENCY` | `2` | Chapters downloaded in parallel |

`server/.env` is loaded automatically if it exists.

Turborepo runs in strict env mode, so any new server variable must also be
added to `globalPassThroughEnv` in `turbo.json` or it will be stripped before
the task sees it.

## Running on Windows in a container

`windows/install.ps1` builds a Docker/Podman container, bind-mounts
`server/data`, and installs a tray app for status, start/stop/restart, logs and
opening the data folder. It starts at user sign-in; it is not a boot-time
Windows service. See [windows/README.md](windows/README.md) for install,
dry-run, uninstall, and the startup tradeoff.

## Read on your phone with Tailscale

The short version: the PC runs the server, the phone is the reader, and
Tailscale connects them without exposing anything to the internet.

1. On the PC, install Tailscale and sign in. Then install the server and tray
   app by following [windows/README.md](windows/README.md). That one-time
   installer needs an elevated PowerShell.
2. On the phone, install Tailscale and sign in with the same account.
3. On the phone, install the Yogganga APK from the
   [nightly release](https://github.com/SergioJuniorCE/Yogganga/releases/download/nightly/yogganga-nightly.apk).
4. Open Yogganga, enter the server URL shown by the tray on the PC (**Copy
   server URL**), and sign in. On a fresh server the first account is the
   owner; after that, new accounts need `MANGA_INVITE_CODE`.
5. Search MangaDex, follow a series, and open a chapter. The default "new" mode
   only downloads new chapters; older chapters stream from MangaDex. Tap the
   download icon on a chapter to keep it on the server.

The URL looks like `http://your-pc.your-tailnet.ts.net:8787`. If the phone
cannot connect, see [the troubleshooting
section](windows/README.md#troubleshooting).

## App

```bash
pnpm dev:app
```

Scan the QR code with Expo Go, or press `a` / `i` to open an emulator. To skip
typing the server address on every fresh install:

```bash
EXPO_PUBLIC_SERVER_URL=http://192.168.1.20:8787 pnpm dev:app
```

### First login

The first account created on a fresh server needs no invite code. It becomes
the owner, and everything else is available to it immediately. After that,
registration requires `MANGA_INVITE_CODE` — remove the variable to close
signups entirely.

## Accounts, not a shared password

- Passwords are hashed with `scrypt` (per-user salt, 64-byte key) and compared
  in constant time.
- Sessions are 32 random bytes; only their SHA-256 is stored in the database.
  The token lives in `expo-secure-store` on the phone.
- Login attempts are throttled to 10 failures per 15 minutes per IP + username.
- Every route except health, login, and register requires a session, including
  the image files.
- Sessions last 180 days and are revoked on sign out.

Follows and reading progress are per user. Downloads are shared: a chapter is
fetched once and everyone streams the same files. If any follower's download
rule covers a chapter, the server downloads it.

## Letting friends in

**Tailscale (recommended).** Install it on the server and on their phones, then
use the Tailscale hostname or IP in the app. Nothing is exposed to the internet.

**Reverse proxy.** If you need public access, put Caddy or nginx in front with
TLS. Do not expose plain HTTP — the bearer token is the only thing protecting
the library.

## API

```
POST /api/auth/register     { username, password, invite }
POST /api/auth/login        { username, password } → { token, user }
POST /api/auth/logout
GET  /api/auth/me

GET  /api/search?q=&limit=&offset=
GET  /api/manga/:id[?refresh=1]

GET  /api/library
PUT  /api/library/:id       { downloadMode: "new" | "all" | "none" }
DELETE /api/library/:id
POST /api/library/:id/mode  { downloadMode }

GET  /api/history?limit=
GET  /api/chapters/:id
PUT  /api/chapters/:id/progress  { page, totalPages, completed }
POST /api/chapters/:id/download
POST /api/refresh
GET  /files/...
```

All of these except health/login/register need `Authorization: Bearer <token>`.

## Repo commands

| Command | Does |
| --- | --- |
| `pnpm dev` | Server watch + Metro |
| `pnpm dev:server` | Server only |
| `pnpm dev:app` | Expo only |
| `pnpm start` | Server without watch |
| `pnpm typecheck` | `tsc --noEmit` in both packages |

## Nightly builds and updates

The Android workflow publishes the `nightly` release only when `main` has moved
since the last one; a manual run always rebuilds. The app checks that release on
launch and offers to download and install it. Android always shows its installer
prompt — silent updates would require a store or a device-owner install.

Every release must be signed with the same key or Android refuses the update.
Generate a keystore once, back it up, and add it as repository secrets:

```bash
keytool -genkeypair -v -storetype PKCS12 -keystore release.keystore \
  -alias yogganga -keyalg RSA -keysize 2048 -validity 10000
base64 -w0 release.keystore > release.keystore.b64
gh secret set ANDROID_KEYSTORE_BASE64 --repo SergioJuniorCE/Yogganga < release.keystore.b64
gh secret set ANDROID_KEYSTORE_PASSWORD --repo SergioJuniorCE/Yogganga
gh secret set ANDROID_KEY_ALIAS --repo SergioJuniorCE/Yogganga --body yogganga
gh secret set ANDROID_KEY_PASSWORD --repo SergioJuniorCE/Yogganga
```

On Windows:

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("release.keystore")) |
  Set-Content -NoNewline -Encoding ascii release.keystore.b64
```

Keep the keystore backed up and out of git.

## Known limits

- One server is one shared library. Users have their own follows and progress,
  but not their own storage.
- MangaDex lists the same chapter once per scanlation group; the server keeps
  the version with the most pages, then the most recent upload.
- Resume position uses an estimated page height, so it can land a page off in
  chapters with unusual page sizes.
- No notifications, no OPDS, no per-user "mark all read" yet.
- There is no password-reset flow. To let someone start over, delete their row
  in `server/data/manga.db` (`DELETE FROM users WHERE username = '...'`) and
  they can register again with the invite code.
- MangaDex content is largely fan scanlation. Buy the volumes you care about.
