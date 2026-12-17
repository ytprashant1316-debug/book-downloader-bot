# Anna's Archive & Libgen Book Downloader

[![Try on Telegram](https://img.shields.io/badge/Try%20on-Telegram%20(@bookpdf90bot)-26A5E4?logo=telegram&logoColor=white)](https://t.me/bookpdf90bot)

A Python toolkit for searching and downloading e-books (PDF, EPUB, etc.) from Libgen mirrors with automatic mirror discovery. It includes a full-featured **multi-user Telegram bot** (`telegram_bot.py`) and an **interactive CLI** (`main.py`) backed by local SQLite caching.

---

## Features

### Telegram Bot (`telegram_bot.py`)
- **Flexible Search**: Search via `/search <query>`, hashtags (`#request`, `#bookrequest`, `#Requestion`), plain text, or direct `/md5_<md5>` commands.
- **Indexed Channel/Group Database**: Connect Telegram groups/channels as book sources (`/connectdb`), backfill history via Telethon MTProto (`/index`), auto-index newly posted documents, and search them with `/dbsearch`.
- **Progress Tracking & Concurrency**: Real-time download and upload progress bars with a concurrency limit (max 3 simultaneous downloads).
- **Routing & Access Control**:
  - Deliver files to PM or a connected group (`/mode`, `/connect`).
  - Configure search triggers separately for PM and groups (`/mode search`, `/setsearchmode`).
  - Optional force-subscribe channel gate (`/forcesub`), daily per-user download limits (`/setlimit`), and PM auto-delete timers (`/auto_delete`, `/deletetime`).
- **Admin Tools**: Broadcast messages to all PM users (`/broadcast`), forward files to a dump channel (`/dump`), customize welcome/no-result messages (`/setwelcome`, `/noresult`), and inspect bot stats (`/stats`, `/status`).
- **Persistence**: Uses MongoDB (`MONGO_URI`) for global settings, users, DB sources, and indexed books, with local JSON fallbacks (`config.json`, `pm_users.json`, `download_counts.json`).

### Interactive CLI (`main.py`)
- Search Libgen with pagination and format filters (`pdf`, `epub`, or both).
- Inspect book metadata (title, author, publisher, year, ISBN) and resolve direct download links (`Libgen.li` and `Z-Library`).
- Local SQLite cache (`books_cache.db`) to track downloaded files by MD5 and prevent duplicate downloads.

### Mirror & Network Resilience
- Automatic mirror discovery from `shadowlibraries.github.io` with static fallback lists (`domain.py`).
- Browser TLS fingerprint impersonation (`curl_cffi` with `chrome120`) and Cloudflare bypass (`cloudscraper`) with required `Referer` headers for Libgen `ads.php` / `get.php`.

---

## Project Structure

```text
annas_archive/
├── telegram_bot.py          # Main Telegram bot (handlers, UI, admin, MongoDB, Telethon indexer)
├── main.py                  # Interactive CLI entry point for searching & downloading
├── libgen_search.py         # Libgen search scraper, relevance scoring, and format filtering
├── libgen_li_handler.py     # Resolves direct get.php links and downloads books from Libgen mirrors
├── book_info.py             # Fetches and parses book metadata from Libgen ads.php pages
├── download_links.py        # Builds download options and manages CLI download + SQLite caching
├── external_link_handler.py # Generates Z-Library and Libgen.li links from an MD5 hash
├── domain.py                # Auto-discovers working Anna's Archive and Libgen mirrors
├── http_client.py           # curl_cffi HTTP client with cookie loading and browser impersonation
├── fetcher.py               # Rate-limited SafeFetcher with automatic domain switching
├── search.py                # Anna's Archive search URL builder
├── grab_result.py           # HTML parser for Anna's Archive search result pages
├── header.py                # Rotating browser User-Agent header pool
├── database.py              # SQLite caching layer (books_cache.db)
├── bot_config.py            # JSON config helper for bot_config.json
├── config.json              # Local persisted bot settings
├── bot_config.json          # Auxiliary bot configuration
├── .env.example             # Environment variable template
└── requirements.txt         # Python dependencies
```

---

## Setup & Installation

### 1. Prerequisites
- Python 3.10 or higher
- A Telegram Bot Token from [@BotFather](https://t.me/BotFather)
- *(Optional, recommended for the bot)* A MongoDB URI (e.g., MongoDB Atlas)
- *(Optional, for `/index`)* Telegram API credentials (`TG_API_ID`, `TG_API_HASH`) from [my.telegram.org](https://my.telegram.org)

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables
Copy `.env.example` to `.env` and fill in your credentials:

```bash
cp .env.example .env
```

| Variable | Required | Description |
|---|---|---|
| `TELEGRAM_BOT_TOKEN` | Yes (Bot) | Bot token from `@BotFather` |
| `MONGO_URI` | Recommended | MongoDB connection string for persistent config, users, and indexed books |
| `OWNER_ID` / `OWNER_IDS` | Yes (Bot) | Your Telegram user ID (comma-separated for multiple owners) |
| `TG_API_ID` | Optional | MTProto API ID for `/index` chat history backfilling |
| `TG_API_HASH` | Optional | MTProto API Hash for `/index` chat history backfilling |

> **Security Note:** Never commit `.env`, `cookies.json`, or `*.session` files to version control.

---

## Usage

### Run the Telegram Bot
```bash
python telegram_bot.py
```

### Run the Interactive CLI
```bash
python main.py
```
Follow the prompts to enter a search query, page number, and preferred format (`pdf`, `epub`, or `both`), then select a book to view details or download it to `downloads/`.

### Initialize the Local SQLite Database (Standalone)
```bash
python database.py
```

---

## Telegram Bot Commands

### User Commands
| Command | Description |
|---|---|
| `/start` | Start the bot (also supports MD5 deep links) |
| `/help` | Show available commands and current bot settings |
| `/search <query>` | Search for a book |
| `/dbsearch <query>` | Search only the indexed Telegram database sources |
| `/md5_<md5>` | Fetch/download a book directly by its MD5 hash |
| `/stats` | Show bot statistics |

### Admin Commands
| Command | Description |
|---|---|
| `/status` | Display full bot status and configuration summary |
| `/service on\|off` | Enable or disable the bot globally |
| `/mode pm\|group` | Set file delivery target |
| `/mode search <mode> [pm\|group]` | Set search trigger mode (`all`, `slash`, `hashtag`, `text`) |
| `/setsearchmode <mode>` | Set search mode |
| `/connect` / `/disconnect` | Connect or disconnect the current group as delivery target |
| `/enablepm` / `/disablepm` | Allow or ignore private messages |
| `/pm_search on\|off` | Toggle searching in private messages |
| `/setwelcome <text>\|off` | Set welcome message (reply to a photo to include an image) |
| `/welcome pm\|group on\|off` | Toggle welcome message per chat type (PM only) |
| `/noresult <text>\|off` | Customize the "no results found" message |
| `/auto_delete on\|off` | Toggle auto-deletion of bot messages in PM |
| `/deletetime <duration>` | Set PM auto-delete delay (e.g. `120s`, `2m`, `1h`) |
| `/read on\|off` | Toggle the Read button setting |
| `/forcesub on\|off` | Require users to join the configured channel before searching |
| `/dump <channel_id>\|off` | Set or disable a dump channel for delivered files |
| `/setlimit <number>` | Set daily per-user download limit (`0` = unlimited) or `/setlimit reset <user_id>` |
| `/broadcast <message>` | Broadcast a message (or replied message) to all PM users |

### Database Source Commands (Admin)
| Command | Description |
|---|---|
| `/connectdb` | Register the current group/channel as a book database source |
| `/index [start_url] [last_url]` | Backfill and index a range of posts (run `/index` alone for guided flow) |
| `/cancel` | Cancel an active indexing job |
| `/showdbs` | List connected database sources and book counts |
| `/removedb <this\|chat_id\|title> [--wipe]` | Remove a database source (optionally wipe indexed records) |
