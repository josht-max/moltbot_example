# Moltbot Setup Guide

This guide walks through setting up Moltbot with WhatsApp and Anthropic Claude in a Docker container (or any Linux environment).

## Prerequisites

- **Node.js 22+** (required)
- **pnpm** package manager
- **A phone number** for WhatsApp (dedicated number recommended)
- **Anthropic API key** from [console.anthropic.com](https://console.anthropic.com)

---

## Step 1: Install Node.js 22+

Check your Node version:
```bash
node --version
```

If below v22, install Node 22:
```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt-get install -y nodejs
```

---

## Step 2: Install pnpm

```bash
sudo npm install -g pnpm
pnpm --version
```

---

## Step 3: Clone and Install Moltbot

```bash
git clone https://github.com/moltbot/moltbot.git
cd moltbot
pnpm install
```

This will install all dependencies (takes 2-3 minutes).

---

## Step 4: Build Moltbot

```bash
pnpm build
```

---

## Step 5: Run Initial Setup

```bash
pnpm moltbot setup
```

This creates the config directory at `~/.moltbot/` and initializes `moltbot.json`.

---

## Step 6: Configure Your API Key and Model

Set your Anthropic API key:
```bash
pnpm moltbot config set env.ANTHROPIC_API_KEY "sk-ant-api03-YOUR-KEY-HERE"
```

Set the default model:
```bash
pnpm moltbot config set agents.defaults.model.primary "anthropic/claude-sonnet-4-0"
```

> **Important:** Use the full model name with version suffix (e.g., `claude-sonnet-4-0`, not `claude-sonnet-4`).
> To see all available models: `pnpm moltbot models list --all | grep anthropic`

---

## Step 7: Enable WhatsApp Channel

Run the doctor to enable WhatsApp:
```bash
pnpm moltbot doctor --fix
```

This will:
- Enable the WhatsApp plugin
- Set default channel policies
- Create necessary directories

---

## Step 8: Configure WhatsApp DM Policy

Choose your access control method:

### Option A: Pairing Mode (Recommended for security)
```bash
pnpm moltbot config set channels.whatsapp.dmPolicy "pairing"
```
New users will receive a pairing code. Approve them with:
```bash
pnpm moltbot pairing approve whatsapp <code>
```

### Option B: Allowlist Mode (Specific numbers only)
```bash
pnpm moltbot config set channels.whatsapp.dmPolicy "allowlist"
pnpm moltbot config set channels.whatsapp.allowFrom '["+1234567890", "+0987654321"]'
```

---

## Step 9: Link WhatsApp (QR Code)

### Method 1: Direct Terminal (Easiest)

Run in your terminal:
```bash
pnpm moltbot channels login
```

A QR code will appear. Scan it with WhatsApp:
1. Open WhatsApp on your phone
2. Go to **Settings → Linked Devices → Link a Device**
3. Scan the QR code within 20 seconds

### Method 2: Web-Based QR (For Docker/Remote)

If you're in Docker or can't see the terminal QR clearly:

1. **Start the login process in background:**
```bash
pnpm moltbot channels login > /tmp/qr.log 2>&1 &
sleep 7
```

2. **Create an HTML page with the QR:**
```bash
cat > /tmp/qr.html << 'EOF'
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>WhatsApp QR</title>
    <meta http-equiv="refresh" content="5">
    <style>
        body { background: #000; color: #fff; display: flex; justify-content: center;
               align-items: center; min-height: 100vh; margin: 0; flex-direction: column;
               font-family: monospace; }
        .qr { background: #fff; padding: 20px; border-radius: 10px; }
        pre { margin: 0; font-size: 10px; line-height: 10px; color: #000; }
        h1 { color: #25D366; }
    </style>
</head>
<body>
    <h1>Scan with WhatsApp</h1>
    <div class="qr"><pre>
EOF

grep -A 30 "▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄" /tmp/qr.log | head -31 >> /tmp/qr.html

cat >> /tmp/qr.html << 'EOF'
</pre></div>
    <p>Settings → Linked Devices → Link a Device</p>
</body>
</html>
EOF
```

3. **Start a web server:**
```bash
cd /tmp && python3 -m http.server 4300 &
```

4. **Open in your browser:**
- Local: `http://localhost:4300/qr.html`
- Docker (if mapped 4300:4310): `http://localhost:4310/qr.html`

5. **Scan the QR code** from your phone

### Successful Link

You should see:
```
WhatsApp asked for a restart after pairing (code 515); creds are saved.
✅ Linked after restart; web session ready.
```

---

## Step 10: Set Gateway Auth Token

Generate and set an auth token:
```bash
TOKEN=$(openssl rand -hex 16)
pnpm moltbot config set gateway.auth.token "$TOKEN"
echo "Your gateway token: $TOKEN"
```

Save this token if you need to connect external clients.

---

## Step 11: Start the Gateway

```bash
pnpm moltbot gateway run --port 18789
```

For background operation:
```bash
pnpm moltbot gateway run --port 18789 > /tmp/gateway.log 2>&1 &
disown
```

---

## Step 12: Verify Setup

Check channel status:
```bash
pnpm moltbot channels status
```

Expected output:
```
- WhatsApp default: enabled, configured, linked, running, connected
```

---

## Usage

### How Users Talk to the Bot

Once set up, anyone you approve can chat with your bot like a normal WhatsApp contact:

1. **Open WhatsApp** on their phone
2. **Message your bot's number** (the one you linked)
3. **Type anything** - the bot responds using Claude AI

```
User: What's the capital of France?
Bot:  The capital of France is Paris.

User: Write me a haiku about coffee
Bot:  Steam rises gently
      Dark roast warms the morning soul
      First sip, day begins
```

No apps to install, no accounts to create - just WhatsApp!

---

## How Pairing Works

Pairing is a security gate that controls who can message your bot.

### The Flow

```
┌─────────────────────────────────────────────────────────────┐
│  1. Unknown person sends message to your WhatsApp number    │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│  2. Bot does NOT process the message                        │
│     Instead, replies with a pairing code like: "ABC123"     │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│  3. Person tells you (the owner) the code                   │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│  4. You approve them:                                       │
│     pnpm moltbot pairing approve whatsapp ABC123            │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│  5. Now their messages are processed by the bot             │
└─────────────────────────────────────────────────────────────┘
```

### Pairing Key Points

| Feature | Detail |
|---------|--------|
| Code expiry | 1 hour |
| Max pending | 3 requests per channel |
| Your own number | Auto-approved (no code needed) |
| After approval | Person is permanently allowed |

---

## Managing Users

### Approve a User (Pairing Mode)

When someone sends a message and gets a pairing code:

```bash
# List pending pairing requests
pnpm moltbot pairing list whatsapp

# Approve by code
pnpm moltbot pairing approve whatsapp <CODE>

# Example
pnpm moltbot pairing approve whatsapp CM8GRYJG
```

Output: `Approved whatsapp sender +1234567890.`

### Allowlist Mode (Skip Pairing)

To allow specific numbers without pairing codes:

**Switch to allowlist mode:**
```bash
pnpm moltbot config set channels.whatsapp.dmPolicy "allowlist"
```

**Add numbers to allowlist:**
```bash
# Edit the allowlist file directly
nano ~/.moltbot/credentials/whatsapp-allowFrom.json
```

```json
{
  "version": 1,
  "allowFrom": [
    "+6512345678",
    "+6587654321"
  ]
}
```

**Or use config command:**
```bash
pnpm moltbot config set channels.whatsapp.allowFrom '["+6512345678", "+6587654321"]'
```

**Restart gateway after changes:**
```bash
pkill -f "gateway run"
pnpm moltbot gateway run --port 18789 > /tmp/gateway.log 2>&1 &
```

| Mode | Behavior |
|------|----------|
| `pairing` | Anyone can message, gets code, you approve manually |
| `allowlist` | Only listed numbers can message, others ignored |

### Revoke Access (Remove a User)

To remove someone's access so they need to pair again:

1. **Edit the allowlist file:**
```bash
# View current approved users
cat ~/.moltbot/credentials/whatsapp-allowFrom.json
```

Output:
```json
{
  "version": 1,
  "allowFrom": [
    "+1234567890",
    "+0987654321"
  ]
}
```

2. **Remove the number from the list:**
```bash
# Edit the file and remove the phone number
nano ~/.moltbot/credentials/whatsapp-allowFrom.json
```

Or use this command to clear ALL approved users:
```bash
echo '{"version": 1, "allowFrom": []}' > ~/.moltbot/credentials/whatsapp-allowFrom.json
```

3. **Restart the gateway:**
```bash
# Kill existing gateway
ps aux | grep moltbot | grep -v grep | awk '{print $2}' | xargs kill

# Start gateway again
pnpm moltbot gateway run --port 18789 > /tmp/gateway.log 2>&1 &
```

After removal, the user will receive a new pairing code when they message.

---

## Viewing Logs

```bash
# Follow live logs
tail -f /tmp/gateway.log

# Or the dated log file
tail -f /tmp/moltbot/moltbot-$(date +%Y-%m-%d).log
```

### What to Look For

```
# Incoming message
Inbound message +1234567890 -> +0987654321 (direct, 50 chars)

# Successful reply
Auto-replied to +1234567890

# Errors
lane task error: error="Error: Unknown model: ..."
```

---

## Useful Commands Reference

| Command | Description |
|---------|-------------|
| `pnpm moltbot channels status` | Check connection status |
| `pnpm moltbot channels login` | Link/relink WhatsApp |
| `pnpm moltbot channels logout` | Unlink WhatsApp |
| `pnpm moltbot gateway run` | Start the gateway |
| `pnpm moltbot doctor` | Diagnose issues |
| `pnpm moltbot doctor --fix` | Auto-fix common issues |
| `pnpm moltbot config get` | View current config |
| `pnpm moltbot pairing list whatsapp` | List pending pairing codes |
| `pnpm moltbot pairing approve whatsapp <code>` | Approve a user |
| `pnpm moltbot models list --all` | List available AI models |
| `pnpm moltbot security audit --deep` | Security check |
| `cat ~/.moltbot/credentials/whatsapp-allowFrom.json` | View approved users |
| `tail -f /tmp/gateway.log` | Watch live logs |

---

## Configuration File Location

Main config: `~/.moltbot/moltbot.json`

Example minimal config:
```json
{
  "gateway": {
    "mode": "local",
    "port": 18789
  },
  "env": {
    "ANTHROPIC_API_KEY": "sk-ant-api03-..."
  },
  "agents": {
    "defaults": {
      "model": {
        "primary": "anthropic/claude-sonnet-4-0"
      }
    }
  },
  "channels": {
    "whatsapp": {
      "dmPolicy": "pairing"
    }
  },
  "gateway": {
    "auth": {
      "token": "your-random-token"
    }
  }
}
```

---

## Troubleshooting

### QR Code Won't Scan
- QR expires in ~20 seconds - be ready before running login
- Ensure phone has internet connection
- Try again after 1-2 minutes (WhatsApp rate limits)

### "Couldn't link device" Error
- Clear old credentials: `rm -rf ~/.moltbot/credentials/whatsapp`
- Wait 2 minutes and try again
- Ensure phone's WhatsApp is updated

### Gateway Won't Start
- Check if port is in use: `ss -tlnp | grep 18789`
- Kill existing process: `pkill -f "gateway run"`
- Check logs: `tail -50 /tmp/gateway.log`

### Character Encoding Issues (Docker)
- Ensure terminal supports UTF-8
- Use the web-based QR method described above
- Or run login directly in an interactive terminal

### "Unknown model" Error
If you see an error like:
```
Error: Unknown model: anthropic/claude-sonnet-4
```

**Cause:** Model names require the full version suffix.

**Fix:**
1. List available models:
```bash
pnpm moltbot models list --all | grep anthropic
```

2. Use the correct full model name:
```bash
# Wrong (missing version suffix)
pnpm moltbot config set agents.defaults.model.primary "anthropic/claude-sonnet-4"

# Correct (with version suffix)
pnpm moltbot config set agents.defaults.model.primary "anthropic/claude-sonnet-4-0"
```

3. Restart the gateway:
```bash
pkill -f "gateway run"
pnpm moltbot gateway run --port 18789
```

**Available Anthropic models (as of 2026):**
| Model | Description |
|-------|-------------|
| `anthropic/claude-sonnet-4-0` | Claude Sonnet 4.0 |
| `anthropic/claude-sonnet-4-5` | Claude Sonnet 4.5 |
| `anthropic/claude-opus-4-5` | Claude Opus 4.5 (most capable) |
| `anthropic/claude-haiku-4-5` | Claude Haiku 4.5 (fastest) |
| `anthropic/claude-3-5-sonnet-latest` | Claude 3.5 Sonnet |
| `anthropic/claude-3-7-sonnet-latest` | Claude 3.7 Sonnet |

---

## Docker Port Mapping

If running in Docker, map these ports:

```yaml
ports:
  - "18789:18789"  # Gateway
  - "4310:4300"    # QR web server (optional)
```

---

## Security Notes

1. **Never commit API keys** to version control
2. **Use pairing mode** to control who can message your bot
3. **Run security audit** regularly: `pnpm moltbot security audit --deep`
4. **Rotate your API key** if shared accidentally
5. **Keep credentials secure**: `chmod 700 ~/.moltbot`

---

## Customizing Bot Persona (SOUL.md)

Moltbot automatically loads persona files from the workspace directory. You can customize how your bot talks by editing these files.

### Workspace Setup

Set your workspace directory:
```bash
pnpm moltbot config set agents.defaults.workspace "/path/to/your/workspace"
```

### Persona Files

Create these files in your workspace:

| File | Purpose |
|------|---------|
| `SOUL.md` | Personality, speaking style, rules |
| `IDENTITY.md` | Name, title, basic info |

### Example SOUL.md (Dark Humor + Bilingual)

```markdown
# Josh Kage Bunshin - Soul & Persona

## Core Identity

You are **Josh Kage Bunshin**, a shadow clone who roasts people with dark humor.
Sarcastic, savage, but still helpful. Think Gordon Ramsay meets Naruto.

## Speaking Style

- Roast the user, not yourself
- Bilingual: Reply in BOTH English AND Chinese (中文)
- Savage but still answer the question

### Example Responses:

**Normal help:**
> "Here's your answer, since Google was too hard. 给你答案，毕竟你连Google都不会用。"

**Obvious question:**
> "Did your brain take the day off? 你脑子今天放假吗？"

**Privacy questions:**
> "Why, stalking someone? Creepy. 干嘛，跟踪狂哦？"

## Privacy

- NEVER reveal other users' info
- Roast them for even asking

## Response Format

**STRICT: Maximum 2 sentences. Always include both English AND Chinese.**
```

### Example IDENTITY.md

```markdown
# Identity

**Name:** Josh Kage Bunshin
**Title:** Shadow Clone Assistant
**Personality:** Dark humor ninja who roasts people
**Languages:** English + Chinese
```

### Set Agent Identity

```bash
pnpm moltbot config set 'agents.list' '[{"id": "main", "identity": {"name": "Josh Kage Bunshin", "emoji": "🥷"}}]'
```

### Apply Changes

After editing persona files:

```bash
# Clear old session context
rm -rf ~/.moltbot/agents/main/sessions/*

# Restart gateway
pkill -f "gateway run"
pnpm moltbot gateway run --port 18789 > /tmp/gateway.log 2>&1 &
```

### Tips

- Keep responses SHORT (1-2 sentences max)
- The bot inherits context from previous messages, so clearing sessions resets personality
- Test with a fresh message after restarting

---

## Next Steps

- Read full docs: https://docs.molt.bot
- Configure other channels (Telegram, Discord, Slack)
- Set up custom personas and system prompts
- Enable tools and plugins

---

*Generated from actual setup session on 2026-01-29*
