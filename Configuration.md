# Configuration ⚙️

Guide to configuring HrdaNick to suit your server's needs.

## Configuration File Location

The configuration file is located at:
```
plugins/HrdaNick/config.yml
```

## Default Configuration

```yaml
settings:
  custom-advancements: true
  global-tab-complete: true
nicks: {}
```

---

## Settings Explained

### `custom-advancements`

**Type:** Boolean (true/false)

**Default:** `true`

**Description:**
Controls whether custom advancement messages are displayed when a nicked player earns an advancement.

- **`true`** - Advancements are announced with the nickname
- **`false`** - Advancements are announced with the original name

**Example:**

If enabled (`true`):
```
Dragon has made the advancement [The End]
```

If disabled (`false`):
```
Steve has made the advancement [The End]
```

**Recommendation:**
- Set to `false` if you want to hide when admins complete advancements
- Set to `true` for transparency on roleplay servers

**Related Config:**
Also set this game rule on your server:
```
/gamerule announceAdvancements false
```

---

### `global-tab-complete`

**Type:** Boolean (true/false)

**Default:** `true`

**Description:**
Controls whether players' nicknames appear in tab completion and the player list.

- **`true`** - Nicknames show in tab list (press TAB)
- **`false`** - Original names show in tab list

**Example:**

If enabled (`true`):
```
[TAB] Shows: Dragon, Skeleton, Steve
```

If disabled (`false`):
```
[TAB] Shows: John, Alex, Steve (even if they're nicked)
```

**Recommendation:**
- Set to `true` for immersion (players see the nicknames)
- Set to `false` if you want to hide nicked identities

---

### `nicks`

**Type:** Dictionary (Key-Value pairs)

**Default:** `{}`

**Description:**
This section stores all active nicknames on your server. You generally don't edit this manually - the plugin manages it automatically.

**Format:**
```yaml
nicks:
  PlayerUUID: NickName
  a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d: Dragon
  b2c3d4e5-f6a7-4b8c-9d0e-1f2a3b4c5d6e: Skeleton
```

**Note:** Players are identified by UUID (not username) to prevent issues with name changes.

---

## Full Configuration Template

Here's a complete configuration file with all options:

```yaml
# HrdaNick Configuration File
# Last Updated: 2026-02-22

settings:
  # Whether to use custom advancement messages for nicked players
  # true = Show nickname in advancement message
  # false = Show original name in advancement message
  custom-advancements: true
  
  # Whether nicked players appear with their nickname in the tab list
  # true = Tab list shows nickname
  # false = Tab list shows original name
  global-tab-complete: true

# Stored nicknames (managed by plugin, don't edit manually)
nicks: {}
```

---

## How to Configure

### Method 1: Edit config.yml Directly

1. Stop your server
2. Open `plugins/HrdaNick/config.yml`
3. Edit the values
4. Save the file
5. Restart server OR run `/nick reload`

### Method 2: Reload Configuration In-Game

After editing the config file:
```
/nick reload
```

Console output:
```
[HrdaNick] Configuration reloaded successfully!
```

---

## Configuration Examples

### Example 1: Immersive Roleplay Server

```yaml
settings:
  custom-advancements: true
  global-tab-complete: true
nicks: {}
```

**Why:**
- Players see nicknames in tab list (feels real)
- Advancements show with nicknames (immersive)

---

### Example 2: Hidden Admin Nicknames

```yaml
settings:
  custom-advancements: false
  global-tab-complete: false
nicks: {}
```

**Why:**
- Tab list shows real names (admins hidden)
- Advancements show real names (admins not exposed)

---

### Example 3: Fun/Event Server

```yaml
settings:
  custom-advancements: true
  global-tab-complete: true
nicks: {}
```

**Why:**
- Everyone sees the fun nicknames
- Advancements are part of the fun

---

## Understanding the nicks Section

### What is stored here?

The `nicks` section stores which players currently have nicknames:

```yaml
nicks:
  a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d: Superman
  b2c3d4e5-f6a7-4b8c-9d0e-1f2a3b4c5d6e: Dragon
```

### Find Your UUID

To find your Minecraft UUID:
```
https://api.mojang.com/users/profiles/minecraft/YourUsername
```

Or in-game:
```
/data get entity @s UUID
```

### Manual Reset

To manually reset all nicknames:
1. Stop your server
2. Edit `config.yml`
3. Clear the nicks section:
   ```yaml
   nicks: {}
   ```
4. Save and restart

Or use the command:
```
/nick resetall
```

---

## Troubleshooting Configuration

### ❌ Changes not taking effect
**Solution:**
- Run `/nick reload` after editing
- Or restart the server

### ❌ config.yml is empty
**Solution:**
- Delete it and restart server
- Plugin will regenerate it with defaults

### ❌ Advancements still showing original name
**Solution:**
- Set game rule: `/gamerule announceAdvancements false`
- Set `custom-advancements: false` in config

### ❌ Tab list showing wrong names
**Solution:**
- Check `global-tab-complete` setting
- Run `/nick reload`
- Have players rejoin

---

## Advanced Configuration Tips

### Tip 1: Server Rule Compatibility

Always use this command with HrdaNick:
```
/gamerule announceAdvancements false
```

This prevents double announcements.

### Tip 2: Reset Everything

To completely reset all nicknames:

**Option A - In-Game:**
```
/nick resetall
```

**Option B - File Edit:**
1. Stop server
2. Edit `config.yml`
3. Change `nicks:` section to `nicks: {}`
4. Restart

### Tip 3: Backup Configuration

Keep a backup of your config:
```bash
cp plugins/HrdaNick/config.yml plugins/HrdaNick/config.yml.backup
```

---

## Default Behavior

If you don't change anything and keep defaults:

```yaml
settings:
  custom-advancements: true
  global-tab-complete: true
nicks: {}
```

**This means:**
- ✅ Players can use `/nick` commands
- ✅ Nicknames show in tab list
- ✅ Advancements show with nicknames
- ✅ Plugin works out of the box

---

## Next Steps

1. Configure the plugin to match your server style
2. Run `/nick reload` to apply changes
3. Check [Commands](Commands) for usage
4. See [Permissions](Permissions) for access control

**Need help?** Check [Troubleshooting](Troubleshooting) or [FAQ](FAQ)

**Last Updated:** 2026-02-22