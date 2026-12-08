<div align="center">

# CommonThread / Haul Media Hosting & Device Backup

**Serverless universal media hosting engine, Google-Drive-style Cloud Storage + Device Backup platform, and Developer REST API built on Cloudflare Workers, Telegram Bot Pool, Cloudflare R2, and Cloudflare D1.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)
[![Cloudflare Pages](https://img.shields.io/badge/Cloudflare-Pages%20%26%20Workers-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)](https://pages.cloudflare.com/)
[![Cloudflare D1](https://img.shields.io/badge/Database-Cloudflare%20D1-F38020?style=for-the-badge&logo=sqlite&logoColor=white)](https://developers.cloudflare.com/d1/)
[![Cloudflare R2](https://img.shields.io/badge/Object%20Storage-Cloudflare%20R2-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)](https://developers.cloudflare.com/r2/)
[![Telegram Bot API](https://img.shields.io/badge/Storage-Telegram%20Bot%20API-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://core.telegram.org/bots/api)

<br/>

[**Web Uploader**](https://media-hosting.dhyeyp254.workers.dev/) • [**Device Backup Web**](https://media-hosting.dhyeyp254.workers.dev/backup) • [**Pricing & Plans**](https://media-hosting.dhyeyp254.workers.dev/pricing) • [**Developer API Docs**](https://media-hosting.dhyeyp254.workers.dev/docs) • [**ShareX Config**](https://media-hosting.dhyeyp254.workers.dev/api/sharex) • [**Deployment Guide**](#deployment-guide) • [**API Reference**](#developer-api-reference)

</div>

---

## Overview

This repository combines **Haul (Cloud Media Hosting & Developer REST API)** and **TGbackup (Personal PC/Laptop/Mobile Device Backup & Telegram File Shelf)** into one unified platform:

1. **Cloud Storage (`/` & `/admin`):** Upload, host, stream, and delete any file format via Web UI or REST API (`X-API-Key`), backed by Telegram Cloud Storage (<= 20 MB) and Cloudflare R2 (> 20 MB).
2. **Device Backups (`/backup`, `desktop-client/`, & `/admin`):** Back up local folders/drives from Windows, macOS, Linux, or mobile using Merkle-hash change detection, 1-hour encrypted local DB snapshots, and an interactive Telegram Bot File Shelf (`/shelf`, `/search`, `/stats`).

### Key Highlights

- **Universal Format Support:** Host images, audio, video, documents, scripts, archives, and binaries without arbitrary MIME-type restrictions.
- **Multi-Bot Worker Pool & Backup Channel Replication:**
  - Configure multiple Telegram bot tokens (`TG_BOT_TOKENS` or via `/admin` -> **Bot Pool & Backup Channel**) for load balancing and automatic failover if any bot is deleted or rate-limited.
  - Replicate uploads automatically to a secondary **Backup Channel** (`TG_BACKUP_CHAT_ID` or `/admin`). If the Main Channel is deleted, uploads and downloads seamlessly fail over to the Backup Channel while keeping all existing URLs working.
- **Cache Safety & Per-Token Browser Cache TTL:**
  - Every edge cache hit checks D1 first and returns `404` (purging stale cache) if the file was deleted.
  - Configure `browser_cache_ttl` (`max-age=<ttl>, s-maxage=31536000`) individually per Developer API Token in `/admin` (`0s`, `1m`, `5m`, `1h`, `1d`, `1y`).
  - Deleting a file via `/api/delete` or `/delete-images` removes it from D1, Cloudflare Cache, and Cloudflare R2.
- **Google-Drive-Style `/admin` Dashboard:**
  - **Cloud Storage:** Browse, multi-select, copy links, and batch-delete hosted files (including R2 cleanup).
  - **Device Backups:** Browse backed-up devices/drives (`D:\`, `C:\`), drill into folders, fuzzy-search files/folders, download directly in the browser, or move to `Recently Deleted` (7-day auto-purge cron).
  - **Developer API Tokens:** Issue/revoke tokens, toggle Free (20 MB) vs Premium (500 MB), and set per-token Browser Cache TTL.
  - **Bot Pool & Backup Channel:** Add/remove bot tokens (`getMe`-verified) and configure Main + Backup Channel IDs.
- **Desktop PC/Laptop Client & Windows Installer (`desktop-client/`):**
  - Zero-dependency Python Merkle-hash watcher ([auto_backup.py](desktop-client/auto_backup.py)), desktop GUI ([gui_app.py](desktop-client/gui_app.py)), and Inno Setup Windows installer script ([TelegramBackup.iss](desktop-client/installer/TelegramBackup.iss)).
  - Features full-device backup (`D:\` first, unified `C:\` hierarchy), >50 MB grouped `sendMediaGroup` chunking, auto-created Forum Topics per folder, Telegram rate-limit pacing + `429` retry, and 1-hour hash-checked encrypted DB snapshots.

---

## Architecture

```mermaid
flowchart TD
    Client["Client: App / Web / Script / ShareX / Desktop .exe"] -->|HTTP Request| CF["Cloudflare Worker (_worker.js + tgbackup.js)"]

    subgraph Replication["Multi-Bot Pool & Channel Replication"]
        CF --> Pool{"Bot Worker Pool (TG_BOT_TOKENS + D1 bot_pool)"}
        Pool -->|"Main Upload"| MainTG[("Main Telegram Channel")]
        MainTG -->|"copyMessage Replica"| BackupTG[("Backup Telegram Channel")]
        CF -->|"Size > 20MB (Premium)"| R2[("Cloudflare R2 Bucket")]
    end

    CF -->|"Metadata, Tokens, Shelf & Trash"| D1[("Cloudflare D1 Database")]
    CF -->|"D1-Verified Edge Cache"| Cache[("Cloudflare Global CDN")]
    Cron["Cron Trigger (0 */6 * * *)"] -->|"Purge >7d Trash"| D1
```

---

## Developer API Reference

### 1. Upload File (`POST /api/upload`)

- **URL:** `https://media-hosting.dhyeyp254.workers.dev/api/upload`
- **Method:** `POST`
- **Authentication** *(any of the following)*:
  - Header: `X-API-Key: ct_dev_...`
  - Header: `Authorization: Bearer ct_dev_...`
  - Query parameter: `?key=ct_dev_...`
  - Form/JSON field: `key=ct_dev_...`

#### Parameters
| Field | Type | Description |
| :--- | :--- | :--- |
| `file` | `File` (Binary) | The file to upload. |
| `url` | `String` *(optional)* | Remote URL to mirror into storage. |
| `name` | `String` *(optional)* | Custom filename. |

---

### 2. Delete File (`POST / DELETE / GET /api/delete`)

Delete one or multiple files using the **same authentication** as `/api/upload` (`X-API-Key`, `Authorization: Bearer`, `?key=`, `delete_token`, or Admin Basic Auth). Removes the file from D1, Cloudflare R2, and Cloudflare Edge Cache.

- **URL:** `https://media-hosting.dhyeyp254.workers.dev/api/delete`
- **Methods:** `POST`, `DELETE`, or `GET`

#### cURL Example
```bash
# Single file delete
curl -X POST https://media-hosting.dhyeyp254.workers.dev/api/delete \
  -H "X-API-Key: ct_dev_YOUR_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://media-hosting.dhyeyp254.workers.dev/1794851338016_im104h.pdf"}'

# Batch delete
curl -X POST https://media-hosting.dhyeyp254.workers.dev/api/delete \
  -H "X-API-Key: ct_dev_YOUR_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{"urls": ["https://media-hosting.dhyeyp254.workers.dev/file1.png", "https://media-hosting.dhyeyp254.workers.dev/file2.pdf"]}'
```

#### Python (`requests`) Example
```python
import requests

API_KEY = "ct_dev_YOUR_TOKEN_HERE"

# Upload
up = requests.post(
    "https://media-hosting.dhyeyp254.workers.dev/api/upload",
    headers={"X-API-Key": API_KEY},
    files={"file": open("report.pdf", "rb")},
).json()
print("Uploaded:", up["url"])

# Delete using the same X-API-Key
dl = requests.post(
    "https://media-hosting.dhyeyp254.workers.dev/api/delete",
    headers={"X-API-Key": API_KEY},
    json={"url": up["url"]},
).json()
print("Deleted:", dl)
```

---

### 3. Other Endpoints

| Endpoint | Method | Description |
| :--- | :--- | :--- |
| `/` | `GET` | Cloud Storage Web Uploader |
| `/backup` | `GET` | Device Backup Web App (PWA) |
| `/upload` | `POST` | Direct browser multipart upload |
| `/hosturl?url=...` | `GET` | Remote URL mirror (SSRF hardened) |
| `/api/1/upload` | `POST` | ImgBB-compatible upload endpoint |
| `/api/info?url=...` | `GET` | File metadata lookup |
| `/api/sharex` | `GET` | Download pre-configured ShareX `.sxcu` |
| `/api/backup`, `/api/backup-group` | `POST` | Device backup & grouped `sendMediaGroup` chunk upload |
| `/api/verify-chat` | `POST` | Verify custom Telegram `chat_id` & Forum permissions |
| `/api/setup-webhook` | `GET` | Register Telegram bot commands (`/shelf`, `/search`, `/stats`, `/mykey`, `/myid`) |
| `/telegram-webhook` | `POST` | Telegram Bot File Shelf & fuzzy search webhook |
| `/admin` | `GET` | Unified Google-Drive-style Dashboard (Cloud Storage, Device Backups, Tokens, Bot Pool) |

---

## Desktop Client & Windows Installer (`desktop-client/`)

Run directly with Python 3.8+ (zero external pip dependencies):
```bash
python desktop-client/gui_app.py
```

Or build the Windows Setup Installer (`desktop-client/dist/TelegramBackupSetup.exe`):
```powershell
cd desktop-client
pip install pyinstaller
python -m PyInstaller --noconfirm --onedir --windowed --name TelegramBackup --icon app_icon.ico --add-data "app_icon.ico;." --paths . gui_app.py
"C:\Program Files (x86)\Inno Setup 6\ISCC.exe" installer/TelegramBackup.iss
```

---

## Environment Variables Reference

Configure these in Cloudflare Dashboard under **Workers & Pages > Settings > Variables and Secrets** (or `wrangler.toml`):

| Variable | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `DATABASE` | D1 Binding | **Yes** | Cloudflare D1 Database binding named `DATABASE`. |
| `TG_BOT_TOKEN` | Secret | **Yes** | Primary Telegram Bot Token from [@BotFather](https://t.me/BotFather). |
| `TG_BOT_TOKENS` | Secret | Optional | Comma-separated extra bot tokens for load balancing & failover. |
| `TG_CHAT_ID` | Secret | **Yes** | Main Telegram Channel / Group ID for storage. |
| `TG_BACKUP_CHAT_ID` | Secret | Optional | Backup replica Channel ID (automatic failover if Main is deleted). |
| `USERNAME` | Variable | **Yes** | Admin dashboard username (default: `admin`). |
| `PASSWORD` | Secret | **Yes** | Admin dashboard password. |
| `DOMAIN` | Variable | Optional | Public domain (default: `media-hosting.dhyeyp254.workers.dev`). |
| `R2_BUCKET` | R2 Binding | Optional | Cloudflare R2 bucket binding named `R2_BUCKET` for files > 20 MB. |
| `API_KEY` | Secret | Optional | Global API key(s). |
| `CF_ACCOUNT_ID` | Variable | Optional | Cloudflare Account ID for `/stats` 24h analytics. |
| `CF_API_TOKEN` | Secret | Optional | Cloudflare Analytics Read token (`cfat_...`) for `/stats`. |
| `ACCESS_KEY` | Secret | Optional | Master access key for `/backup` (users can also generate personal keys via `/mykey`). |

---

## Deployment Guide

1. Copy `wrangler.toml.example` to `wrangler.toml` and fill in your D1 `database_id` and domain (`media-hosting.dhyeyp254.workers.dev`).
2. Set secrets (`TG_BOT_TOKEN`, `TG_CHAT_ID`, `PASSWORD`, and optionally `TG_BOT_TOKENS`, `TG_BACKUP_CHAT_ID`, `CF_API_TOKEN`):
   ```bash
   npx wrangler secret put TG_BOT_TOKEN
   npx wrangler secret put TG_CHAT_ID
   npx wrangler deploy
   ```
3. Visit `https://media-hosting.dhyeyp254.workers.dev/api/setup-webhook` once to register the Telegram bot commands.

---

## License

This project is licensed under the [MIT License](LICENSE).
