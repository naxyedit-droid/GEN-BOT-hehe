# StockGen — Professional Discord Gen Bot

A clean, feature-rich Discord generator bot with **Free**, **Premium**, and **Booster** sections. Built with `discord.py` 2.x and **MongoDB** for persistence. Beautiful embeds, slash commands, role-gated access, cooldowns, blacklist, logs, and stats.

---

## ✨ Features

- **3 tiered sections**: 🆓 Free · 💎 Premium · 🚀 Booster — access gated by roles
- **Slash commands** with autocomplete for service names
- **Stock management**: add via text or `.txt` upload, remove, clear, list
- **DM delivery** — items are sent privately; public channel only shows confirmation
- **Cooldowns** per category (configurable)
- **Blacklist** system to block abusive users
- **Action logs** to a dedicated log channel
- **Per-user stats** — track total gens, top services
- **Professional embeds** with consistent branding
- **MongoDB-backed** — stock, config, blacklist, stats, cooldowns

---

## 📂 Project structure

```
discord-bot/
├── bot.py                  # Entry point
├── config.json             # Legacy (unused — config lives in Mongo now)
├── .env.example            # Copy to .env and fill DISCORD_TOKEN + MONGO_URL
├── requirements.txt
├── cogs/
│   ├── gen.py              # /gen
│   ├── stock.py            # /stock, /addstock, /addstockfile, /removestock, /addservice, /removeservice
│   ├── admin.py            # /setup, /setcooldown, /blacklist, /unblacklist, /stats
│   └── help.py             # /help
└── utils/
    ├── database.py         # MongoDB async layer
    ├── embeds.py           # Branded embed factory
    └── checks.py           # Role / permission helpers
```

---

## 🚀 Step-by-step setup in Visual Studio Code

### 1) Install prerequisites
- **Python 3.10+** → https://www.python.org/downloads/
- **VS Code** → https://code.visualstudio.com/
- **MongoDB** (one of):
  - Local: install MongoDB Community Server → https://www.mongodb.com/try/download/community
  - Or free cloud: MongoDB Atlas → https://www.mongodb.com/atlas (create a free cluster and copy the connection string)

### 2) Create a Discord bot application
1. Go to https://discord.com/developers/applications
2. Click **New Application** → give it a name (e.g. `StockGen`)
3. Go to **Bot** (left sidebar) → **Reset Token** → copy the token (you'll only see it once)
4. Enable **Privileged Gateway Intents** → turn on **SERVER MEMBERS INTENT**
5. Go to **OAuth2 → URL Generator**:
   - Scopes: `bot`, `applications.commands`
   - Bot Permissions: `Send Messages`, `Embed Links`, `Attach Files`, `Read Message History`, `Use Slash Commands`
   - Copy the generated URL, open it, and invite the bot to **your server**.

### 3) Open the project in VS Code
```bash
cd discord-bot
code .
```

### 4) Create a virtual environment & install dependencies
In VS Code terminal (`Ctrl + ` `):

**Windows (PowerShell):**
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

**macOS / Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 5) Configure environment variables
Copy `.env.example` → `.env` and fill in the values:

```
DISCORD_TOKEN=your_bot_token_here
MONGO_URL=mongodb://localhost:27017
DB_NAME=stockgen
```

> If you're using **MongoDB Atlas**, your `MONGO_URL` looks like:  
> `mongodb+srv://<user>:<password>@cluster.xxxxx.mongodb.net/?retryWrites=true&w=majority`

### 6) Run the bot
```bash
python bot.py
```

You should see the StockGen banner in your terminal, and the bot should appear online in your Discord server.

### 7) First-time in-server setup
Run these slash commands inside your Discord server (as an admin):

1. **`/setup`** — configure your channels and roles:
   ```
   /setup
     gen_channel:    #gen
     log_channel:    #gen-logs
     premium_role:   @Premium
     booster_role:   @Booster
     admin_role:     @BotAdmin   (optional — server admins always have access)
   ```

2. **`/addservice`** — create a service in a section:
   ```
   /addservice category: 🆓 Free  service: netflix
   /addservice category: 💎 Premium  service: spotify
   /addservice category: 🚀 Booster  service: disney
   ```

3. **`/addstock`** — add items as text (newline or `|` separated):
   ```
   /addstock category: 🆓 Free  service: netflix
     items:
       user1@example.com:pass1
       user2@example.com:pass2
   ```
   Or upload a `.txt` file:
   ```
   /addstockfile category: 💎 Premium  service: spotify  file: spotify.txt
   ```

4. **`/stock`** — see everything at a glance.

5. **`/gen`** — users generate items. Items are DM'd; the public channel shows a branded confirmation.

---

## 🧾 Command reference

| Command | Who | Description |
|---|---|---|
| `/gen <category> <service>` | Everyone* | Generate an item (sent via DM) |
| `/stock` | Everyone | View all services and counts |
| `/stats [user]` | Everyone | View gen stats |
| `/help` | Everyone | Show this help |
| `/addservice <category> <name>` | Admin | Create a new service |
| `/removeservice <category> <name>` | Admin | Delete a service |
| `/addstock <category> <service> <items>` | Admin | Add lines as text |
| `/addstockfile <category> <service> <file>` | Admin | Add lines from `.txt` upload |
| `/removestock <category> <service>` | Admin | Clear all stock of a service |
| `/setup` | Admin | Configure channels & roles |
| `/setcooldown <category> <seconds>` | Admin | Set cooldown per category |
| `/blacklist <user>` | Admin | Blacklist a user |
| `/unblacklist <user>` | Admin | Unblacklist a user |

*Free is open to everyone. Premium and Booster require the configured roles (or server boosters are auto-Booster).*

---

## 🔒 Tier access logic

- **Free** → anyone
- **Premium** → users with the configured Premium role
- **Booster** → users with the configured Booster role **OR** native Discord server boosters (Nitro boost)
- **Blacklisted** users cannot run `/gen`

---

## ⚙️ Default cooldowns

| Tier | Default |
|---|---|
| Free | 1 hour |
| Premium | 10 minutes |
| Booster | 1 minute |

Change with `/setcooldown`.

---

## 🛠️ Troubleshooting

- **Slash commands not showing** → wait up to 1 hour for global sync, or reinvite the bot with `applications.commands` scope.
- **`Privileged intent` error** → enable **SERVER MEMBERS INTENT** in the Discord Developer Portal → Bot page.
- **Can't DM user** → user must have **Allow direct messages from server members** enabled.
- **Mongo connection error** → verify `MONGO_URL` and that MongoDB is running (`mongosh` or Atlas network access).

---

## ☁️  Deploy 24/7 on Railway (recommended, free $5/mo credit)

Railway will run your bot 24/7 without you needing to keep VS Code open.

### 1) Prerequisites
- GitHub account with the bot code pushed (use the **"Save to GitHub"** button in Emergent)
- A MongoDB connection string from **MongoDB Atlas** (free) — https://www.mongodb.com/atlas  
  Make sure to allow connections from anywhere in Atlas → Network Access → `0.0.0.0/0`

### 2) Deploy
1. Go to https://railway.app and sign in with GitHub
2. Click **New Project → Deploy from GitHub repo** → select your repo
3. If the bot is inside a subfolder (e.g. `discord-bot/`), open the service's **Settings → Root Directory** and set it to `discord-bot`
4. Go to **Variables** and add:
   - `DISCORD_TOKEN` = your bot token
   - `MONGO_URL` = your Atlas connection string
   - `DB_NAME` = `stockgen`
5. Railway auto-detects `railway.json` / `Procfile` / `nixpacks.toml` and starts your bot with `python bot.py`
6. Watch the **Deployments → View Logs** — you should see the StockGen banner

That's it! The bot stays online forever.

### Included deploy files
- `Procfile` — Heroku-style start command
- `railway.json` — Railway native config
- `nixpacks.toml` — Railway Nixpacks builder config (Python 3.11)
- `runtime.txt` — Python version hint for Heroku/Render
- `Dockerfile` + `.dockerignore` — for any Docker-based host (Fly.io, Render Docker, VPS)

### Other hosts
- **Render** → New → **Background Worker** → select repo → set env vars → uses `Procfile` automatically
- **Fly.io** → `fly launch` inside the folder → uses the `Dockerfile`
- **VPS** → `git clone`, create venv, `pip install -r requirements.txt`, run with `systemd` / `pm2` / `screen`

---

## 🧩 Extending

Add new cogs inside `cogs/`, update `bot.py` `setup_hook` to load them. All DB helpers are in `utils/database.py`.

Enjoy selling your items with a clean, pro-looking gen bot! 🚀
