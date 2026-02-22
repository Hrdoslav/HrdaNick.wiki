# Commands 🎮

Complete list of all HrdaNick commands with examples and explanations.

## Command Overview

| Command | Permission | Description |
|---------|-----------|-------------|
| `/nick <nickname>` | `hrdanick.use` | Change your nickname and skin |
| `/nick reset` | `hrdanick.use` | Reset your nickname to original |
| `/nick set <player> <nickname>` | `hrdanick.admin` | Change someone else's nickname |
| `/nick reset <player\|@a>` | `hrdanick.admin` | Reset a player's or all players' nicknames |
| `/nick list` | `hrdanick.list` | List all players with nicknames |
| `/nick reload` | `hrdanick.admin` | Reload the plugin configuration |
| `/nick resetall` | `hrdanick.admin` | Reset all nicknames (permanent) |
| `/nick help` | `hrdanick.help` | Display help message |

---

## User Commands

### `/nick <nickname>`
Changes your nickname and applies a corresponding skin.

**Usage:**
```
/nick Superman
/nick Skeleton
/nick NotTheAdmin
```

**What happens:**
- Your in-game name changes to the nickname
- Your skin changes to match (if available)
- Other players see you with the new name and skin

**Permissions Required:**
- `hrdanick.use`

**Examples:**
```
/nick Dragon          → Changes you to "Dragon"
/nick Steve           → Changes you to "Steve"
/nick CreeperKing     → Changes you to "CreeperKing"
```

---

### `/nick reset`
Resets your nickname back to your original name and skin.

**Usage:**
```
/nick reset
```

**What happens:**
- Your nickname is removed
- Your skin reverts to your original
- You appear as yourself again

**Permissions Required:**
- `hrdanick.use`

**Example:**
```
/nick reset           → You return to your normal name
```

---

### `/nick help`
Displays the help message with all available commands.

**Usage:**
```
/nick help
```

**Output:**
```
═══════════════════════════════════════
         HrdaNick - Help Menu
═══════════════════════════════════════
/nick <nickname>          - Change your nickname
/nick reset               - Reset your nickname
/nick list                - List all nicked players
/nick set <player> <nick> - Set someone's nickname
/nick reset <player>      - Reset someone's nickname
/nick reload              - Reload configuration
/nick help                - Show this help
═══════════════════════════════════════
```

---

## Admin Commands

> ⚠️ These commands require `hrdanick.admin` permission!

### `/nick set <player> <nickname>`
Changes another player's nickname.

**Usage:**
```
/nick set PlayerName NewNickname
/nick set @s SuperAdmin
/nick set JohnDoe Hacker
```

**What happens:**
- The specified player's nickname changes
- Their skin changes accordingly
- They may need to rejoin to see full effects

**Permissions Required:**
- `hrdanick.admin`

**Examples:**
```
/nick set Steve Dragon         → Steve becomes "Dragon"
/nick set @s Admin             → Changes your nickname to "Admin"
/nick set @a Disguised         → Changes ALL players to "Disguised"
```

---

### `/nick reset <player|@a>`
Resets a player's nickname or all players' nicknames.

**Usage:**
```
/nick reset PlayerName
/nick reset @a
/nick reset @s
```

**What happens:**
- The specified player(s) revert to original names
- Their skins go back to normal
- Changes apply immediately

**Permissions Required:**
- `hrdanick.admin`

**Examples:**
```
/nick reset Steve              → Steve returns to normal
/nick reset @a                 → All players return to normal
/nick reset @a[name=!admin]    → Reset all except "admin"
```

---

### `/nick list`
Shows all players currently using a nickname.

**Usage:**
```
/nick list
```

**Output Example:**
```
═══════════════════════════════════════
      Players with Nicknames
═══════════════════════════════════════
1. Steve → Dragon
2. Alex → Skeleton
3. John → CreeperKing
═══════════════════════════════════════
Total: 3 players with nicknames
```

**Permissions Required:**
- `hrdanick.list`

---

### `/nick reload`
Reloads the plugin configuration without restarting the server.

**Usage:**
```
/nick reload
```

**What happens:**
- Config file is reloaded
- All settings are updated
- No server restart needed

**Permissions Required:**
- `hrdanick.admin`

**Console Output:**
```
[HrdaNick] Configuration reloaded successfully!
```

---

### `/nick resetall`
Permanently resets ALL nicknames on the server and clears the data.

> ⚠️ **WARNING:** This deletes all saved nickname data! Use with caution!

**Usage:**
```
/nick resetall
```

**What happens:**
- All players' nicknames are reset
- Nickname data file is cleared
- Cannot be undone!

**Permissions Required:**
- `hrdanick.admin`

**Console Output:**
```
[HrdaNick] All nicknames have been reset!
```

---

## Selector Support

HrdaNick supports Minecraft selectors for admin commands:

| Selector | Meaning |
|----------|---------|
| `@s` | Yourself |
| `@a` | All players |
| `@p` | Nearest player |
| `@r` | Random player |

**Examples:**
```
/nick set @a TestNick              → Everyone becomes "TestNick"
/nick reset @p                     → Reset nearest player
/nick set @r Confused              → Random player gets nicknamed
```

---

## Command Tips & Tricks

### Tip 1: Check Who's Nicked
```
/nick list
```
Always check this to see active nicknames!

### Tip 2: Bulk Reset Everyone
```
/nick reset @a
```
Quickly return all players to normal.

### Tip 3: Create Events
```
/nick set @a Ghost
# Players become "Ghost"
# Later: /nick reset @a
```

### Tip 4: Admin Disguise
```
/nick set @s Player
# Admin now looks like a regular player
```

---

## Troubleshooting Commands

### Command not working?
1. Check you have the right permission
2. Run `/nick help` to confirm syntax
3. Check [Troubleshooting](Troubleshooting) page

### Player can't use `/nick`?
- Check they have `hrdanick.use` permission
- See [Permissions](Permissions) page

### Changes not showing?
- Have the player rejoin the server
- Run `/nick reload` to refresh

---

**Need help?** Check [FAQ](FAQ) or [Troubleshooting](Troubleshooting)

**Last Updated:** 2026-02-22