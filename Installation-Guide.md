# Installation Guide 📥

This guide will walk you through installing HrdaNick step by step.

## Prerequisites

Before installing HrdaNick, you must have the following plugins already installed on your server:

1. **SkinsRestorer** - For managing player skins
   - Download: [SkinsRestorer Modrinth](https://modrinth.com/plugin/skinsrestorer)

2. **ProtocolLib** - For network packet handling
   - Download: [ProtocolLib Spigot](https://www.spigotmc.org/resources/protocollib.1997/)

3. **NickAPI** - For nickname functionality
   - Download: [NickAPI Spigot](https://www.spigotmc.org/resources/nickapi.25174/)

> ⚠️ **Important:** Install these plugins FIRST before installing HrdaNick!

## Step-by-Step Installation

### Step 1: Download HrdaNick

1. Go to [HrdaNick on Modrinth](https://modrinth.com/plugin/hrdanick)
2. Click the download button for your Minecraft version (1.20+)
3. Save the `HrdaNick.jar` file to your computer

### Step 2: Install on Your Server

1. **Stop your server** - Type `stop` in the console
2. **Navigate to plugins folder** - Open `server/plugins/`
3. **Place the JAR file** - Copy `HrdaNick.jar` into the `plugins/` folder
4. **Start your server** - Run your server startup script

### Step 3: Verify Installation

1. The plugin should generate:
   - `plugins/HrdaNick/` folder
   - `plugins/HrdaNick/config.yml` file
   - `plugins/HrdaNick/players/` folder (for storing nickname data)

2. Check the console for:
   ```
   [HrdaNick] Plugin enabled successfully!
   ```

3. In-game, run:
   ```
   /nick help
   ```
   If you see the help message, you're good to go! ✅

### Step 4: Important Server Configuration

Run this command in your server console to prevent advancement announcements:

```
/gamerule announceAdvancements false
```

This prevents the server from announcing advancements with the original player name when they have a nickname.

## Troubleshooting Installation

### ❌ "Plugin won't load"
- **Cause:** Missing dependencies (SkinsRestorer, ProtocolLib, NickAPI)
- **Solution:** Install all three plugins first and restart

### ❌ "Command not found"
- **Cause:** Plugin didn't load properly
- **Solution:** Check console for errors, restart server

### ❌ "Nicknames not working"
- **Cause:** ProtocolLib version mismatch
- **Solution:** Update ProtocolLib to latest version

### ❌ "Permission denied"
- **Cause:** You don't have permission
- **Solution:** See [Permissions](Permissions) page or use `/op @s` temporarily

## Server Requirements

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| **Java Version** | Java 11 | Java 17+ |
| **Minecraft** | 1.20 | 1.21+ |
| **Server Type** | Spigot | Paper |
| **RAM** | 2GB | 4GB+ |

## Next Steps

Once installed successfully:
1. Check out [Commands](Commands) to see what you can do
2. Learn how to configure the plugin in [Configuration](Configuration)
3. Set up permissions in [Permissions](Permissions)

---

**Need help?** Check [Troubleshooting](Troubleshooting) or [FAQ](FAQ)

**Last Updated:** 2026-02-22