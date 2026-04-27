# Torrent Drive Telegram Bot

Download torrents directly to your Google Drive by sending magnet links via Telegram. Runs entirely on Google Colab.

This is an improved version of [ogkunald/Torrent-Drive-Telegram-Bot-Using-Colab](https://github.com/ogkunald/Torrent-Drive-Telegram-Bot-Using-Colab).

---

## Improvements over the original

- /stop command to cancel active downloads
- /status command with live progress, speed, file size, and ETA
- Auto-updating status message every 30 seconds (edits in place, no spam)
- Download queue — send multiple magnets and they run one after another
- Confirmation step before every download starts
- Stall detection — auto-cancels if no peers found after 2 minutes
- Disk space check before starting a download
- State saved to Drive — queue and history survive session restarts
- Auto-resumes interrupted downloads on notebook restart
- Finished files are moved to Drive and local copy is cleaned up automatically
- Optimized libtorrent settings and extra public trackers for faster speeds
- Download history with /history command

---

## Setup

### 1. Create a Telegram bot

- Open Telegram and search for BotFather
- Send /newbot and follow the prompts
- Copy the token BotFather gives you

### 2. Add the token to Colab Secrets

- Open the notebook in Google Colab
- Click the key icon in the left sidebar (Secrets tab)
- Add a new secret with the name `BOT_TOKEN` and paste your token as the value
- Enable notebook access for the secret

### 3. Mount Google Drive

Run the first cell to mount your Drive:

```python
from google.colab import drive
drive.mount('/content/drive')
```

### 4. Install dependencies

Run the second cell:

```python
!apt install python3-libtorrent
!pip install lbry-libtorrent
```

### 5. Run the bot cell

Run the main bot cell. You should see:

```
Bot started. Restoring state...
Waiting for messages...
```

---

## Runtime settings

**Always select Python 3 with the 2025.07 runtime version.**

Go to Runtime -> Change runtime type and select the 2025.07 runtime. Other versions may have incompatible libtorrent builds.

---

## Commands

| Command | Description |
|---|---|
| Send a magnet link | Start the confirmation flow |
| /confirm | Confirm and start or queue the download |
| /cancel | Abort the pending confirmation |
| /status | Show current download progress |
| /stop | Cancel the active download |
| /queue | Show queued downloads |
| /history | Show last 10 completed downloads |
| /help | Show command list |

---

## Notes

- Free Colab sessions disconnect after 90 minutes of browser inactivity and have a 12-hour hard limit. State is saved to Drive so you can restart and resume without losing your queue or history.
- Completed files are moved from Colab local storage to `/MyDrive/Movies/` automatically.
- If the bot cannot reach Telegram (common in some regions), try disconnecting and reconnecting the runtime to get a different server, or use Colab Pro for more stable connectivity.
