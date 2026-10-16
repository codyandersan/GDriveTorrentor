# CollabBot: P2P Cloud Sync

A Telegram bot that handles peer-to-peer network transfers and routes the downloaded files directly to Google Drive. It runs entirely on Google Colab.

I built this version to learn how to manage asynchronous queues, handle API rate limits, and maintain persistent state across ephemeral cloud environments. It is heavily modified and improved from the original base by [ogkunald](https://github.com/ogkunald/Torrent-Drive-Telegram-Bot-Using-Colab)

> **Disclaimer:** This project was built strictly as an educational experiment to explore asynchronous task management, peer-to-peer (P2P) networking protocols, and API integrations. It is intended only for downloading legally distributable, open-source files like Linux ISOs or public datasets. Users must adhere to the Terms of Service of their cloud computing providers.

## Engineering improvements

- `/stop` command to cancel active transfers
- `/status` command with live progress, speed, file size, and ETA
- Status message that edits in place every 30 seconds to prevent chat spam
- Download queue, so you can send multiple magnet links and they run one after another
- Confirmation step before any transfer starts
- Stall detection that auto-cancels if no peers are found after 2 minutes
- Disk space check before starting a task
- State persistence, so the queue and history survive session restarts
- Auto-resume of interrupted transfers on notebook restart
- Finished files are moved to Drive and local Colab storage is cleaned up automatically
- Tuned libtorrent settings and extra public trackers for better routing speeds
- Transfer history with the `/history` command

## Setup

### 1. Create a Telegram bot

1. Open Telegram and search for BotFather.
2. Send `/newbot` and follow the prompts.
3. Copy the token BotFather gives you.

### 2. Add the token to Colab Secrets

1. Open the notebook in Google Colab.
2. Click the key icon in the left sidebar (Secrets tab).
3. Add a new secret named `BOT_TOKEN` and paste your token as the value.
4. Enable notebook access for the secret.

### 3. Mount Google Drive

Run the first cell:

```python
from google.colab import drive
drive.mount('/content/drive')
```

### 4. Install dependencies

Run the second cell:

```
!apt install python3-libtorrent
!pip install lbry-libtorrent
```

### 5. Run the bot

Run the main bot cell. You should see:

```
Bot started. Restoring state...
Waiting for messages...
```

## Runtime settings

Select **Python 3** with the **2025.07** runtime version. Go to Runtime > Change runtime type and choose 2025.07. Other versions may have incompatible libtorrent builds.

## Commands

| Command | Description |
|---|---|
| Send a magnet link | Start the confirmation flow |
| `/confirm` | Confirm and start or queue the transfer |
| `/cancel` | Abort the pending confirmation |
| `/status` | Show current transfer progress |
| `/stop` | Cancel the active transfer |
| `/queue` | Show queued transfers |
| `/history` | Show last 10 completed transfers |
| `/help` | Show command list |

## Architecture notes

- Cloud environments like Colab are ephemeral and disconnect after browser inactivity or hard time limits. To handle this, the bot saves the queue and history to Google Drive, so operations resume gracefully after a runtime restart.
- Completed files are moved from Colab local storage to `/MyDrive/Downloads/` automatically to manage disk space.
- If the bot cannot reach Telegram (common in some regions due to network blocks), try disconnecting and reconnecting the runtime to get a different server, or use Colab Pro for more stable connectivity.

---

*Project architecture, logic flow, and deployment handled by me, boilerplate code and documentation formatting drafted with the assistance of Claude.*
