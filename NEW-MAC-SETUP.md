# New Mac Setup — Sprinklr VoiceConnect PM Command Center

Use this checklist when setting up this project on a new machine.

---

## Step 1: Transfer the Project Files

This repo is git-tracked, so the cleanest transfer is via GitHub.

**On the old Mac (one-time):**
1. Create a GitHub repo (private recommended): github.com/new
2. In Terminal, from the project folder:
   ```
   git remote add origin https://github.com/YOUR_USERNAME/sprinklr-voiceconnect-pm.git
   git push -u origin main
   ```

**On the new Mac:**
```
git clone https://github.com/YOUR_USERNAME/sprinklr-voiceconnect-pm.git
```

Place it wherever you want it to live (e.g. `~/Desktop/2026/Sprinklr-VoiceConnect-PM`).

---

## Step 2: Install Claude Desktop

1. Download from: https://claude.ai/download
2. Sign in with your Anthropic account (gbourla@gmail.com)
3. Your plugins and conversation history sync to your account automatically

---

## Step 3: Open the Project in Cowork

1. Open Claude desktop app
2. Enter Cowork mode
3. Click "Select folder" and point it at the cloned project directory
4. Claude will load `CLAUDE.md` automatically — the project context is self-contained

---

## Step 4: Re-connect MCP Integrations

These are authenticated locally and require re-auth on each new machine. Plan ~30 minutes.

| Integration | What it does | Re-auth needed? |
|-------------|-------------|-----------------|
| Gmail | Email search, drafts, labels | Yes — Google OAuth |
| Google Calendar | Events, scheduling | Yes — Google OAuth |
| Google Drive | File read/write | Yes — Google OAuth |
| Figma | Design context, mockups | Yes — Figma OAuth |
| Lucid | Diagrams | Yes — Lucid OAuth |

Go to Claude desktop → Settings → Plugins/Connectors to reconnect each one.

---

## Step 5: Verify Memory

Persistent memory lives locally at:
```
~/Library/Application Support/Claude/local-agent-mode-sessions/.../memory/
```

This does **not** transfer via git (intentionally — it may contain personal data).
Claude will rebuild context from `CLAUDE.md` and the project files. Add anything critical back via conversation ("remember that...").

---

## Step 6: Smoke Test

Run these checks to confirm everything is working:

- [ ] Claude loads the project and references VoiceConnect context correctly
- [ ] "Summarise my to-do list for today" returns calendar events (confirms Calendar MCP)
- [ ] "Search my inbox for..." returns results (confirms Gmail MCP)
- [ ] Open `first-90-days/PLAN.md` — confirm pre-start tasks show correct checked state

---

## What's Safe to Skip

- Re-installing Obsidian: `.obsidian/` config is tracked in git, so it'll restore if you use Obsidian
- Re-doing the lesson modules: they're read-only reference material, nothing to configure

---

*Last updated: 2026-06-12*
