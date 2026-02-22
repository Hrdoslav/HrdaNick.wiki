# Troubleshooting 🔧

Common issues and their solutions for HrdaNick.

## Installation Issues

### ❌ Plugin won't load
**Error in console:**
```
[HrdaNick] Failed to load plugin
```

**Possible Causes:**
1. Missing dependencies (SkinsRestorer, ProtocolLib, NickAPI)
2. Java version too old
3. Incompatible Minecraft version

**Solutions:**
1. **Check dependencies:**
   - Install SkinsRestorer
   - Install ProtocolLib
   - Install NickAPI
   - Restart server

2. **Check Java version:**
   ```bash
   java -version
   ```
   Minimum: Java 11, Recommended: Java 17+

3. **Check Minecraft version:**
   - HrdaNick supports 1.20 - 1.21.10
   - Update server if older

4. **Check for errors in console:**
   - Look for detailed error messages
   - Post the error on [Modrinth](https://modrinth.com/plugin/hrdanick)

---

### ❌ "Plugin not found" message
**Error in console:**
```
Unknown command. Type "/help" for help.
```

**Cause:** Plugin didn't load properly

**Solutions:**
1. Check plugin is in `plugins/` folder
2. Check file is named `HrdaNick.jar` (exact name)
3. Check console for load errors
4. Restart server completely
5. Check file isn't corrupted - re-download

---

### ❌ Dependency not found
**Error in console:**
```
[HrdaNick] SkinsRestorer not found!
[HrdaNick] ProtocolLib not found!
```

**Solution:**
```
1. Stop server
2. Download missing plugin from Modrinth/Spigot
3. Place .jar in plugins/ folder
4. Restart server
```

**Dependency Links:**
- [SkinsRestorer](https://modrinth.com/plugin/skinsrestorer)
- [ProtocolLib](https://www.spigotmc.org/resources/protocollib.1997/)
- [NickAPI](https://www.spigotmc.org/resources/nickapi.25174/)

---

## Command Issues

### ❌ Command not working / not recognized
**Error:**
```
Unknown command. Type "/help" for help.
```

**Causes & Solutions:**

1. **Check command syntax:**
   ```bash
   /nick help              # CORRECT
   /nick SuperName         # CORRECT
   /nick set Player Nick   # CORRECT
   /nick                   # WRONG - needs argument
   ```

2. **Check permissions:**
   - You need `hrdanick.use` to use `/nick`
   - Admins need `hrdanick.admin` for admin commands
   - See [Permissions](Permissions) page

3. **Check plugin is loaded:**
   - Run `/plugins` in console
   - Look for `HrdaNick` in the list

4. **Try reloading plugin:**
   ```
   /nick reload
   ```

---

### ❌ "You don't have permission" message
**Error:**
```
You don't have permission to use this command!
```

**Causes & Solutions:**

1. **Check your permissions:**
   - For `/nick <name>`: Need `hrdanick.use`
   - For `/nick set`: Need `hrdanick.admin`
   - For `/nick list`: Need `hrdanick.list`
   - For `/nick reload`: Need `hrdanick.admin`

2. **If you're admin:**
   ```bash
   # Temporarily make yourself op
   /op YourName
   
   # Check your permissions
   /perms
   
   # Give yourself permission (LuckPerms)
   /lp user YourName permission set hrdanick.* true
   ```

3. **Permission plugin issue:**
   - Reload permission plugin
   - Check you're in the right group
   - Have players rejoin

4. **Still not working:**
   - Stop server
   - Check permission plugin config
   - Restart server

See [Permissions](Permissions) page for detailed setup.

---

### ❌ Command help shows empty
**When running `/nick help`, nothing appears**

**Solution:**
- Requires `hrdanick.help` permission
- Give permission and try again

---

## Nickname Issues

### ❌ Nickname won't change
**You run `/nick TestName` but nothing happens**

**Causes & Solutions:**

1. **You don't have permission:**
   ```bash
   /nick help
   ```
   If error appears, you need `hrdanick.use` permission

2. **SkinsRestorer not working:**
   - Check SkinsRestorer is installed
   - Check SkinsRestorer is loaded: `/plugins`
   - Restart server

3. **Invalid nickname:**
   - Nickname too long? (Max usually 16 chars)
   - Contains invalid characters?
   - Try: `/nick Steve` (known player name)

4. **Minecraft version incompatible:**
   - Check your version: 1.20 - 1.21.11
   - Update server if older

5. **Plugin hasn't fully loaded:**
   - Wait a few seconds after server start
   - Try again

---

### ❌ Nickname changes but skin doesn't
**Nickname shows but skin stays original**

**Causes & Solutions:**

1. **SkinsRestorer issue:**
   - Check SkinsRestorer is working
   - Restart SkinsRestorer: `/skins reload`
   - Check SkinsRestorer console for errors

2. **Skin doesn't exist:**
   - Not all names have skins
   - Try a different nickname
   - Some skins may be unavailable

3. **ProtocolLib conflict:**
   - Update ProtocolLib to latest
   - Check console for ProtocolLib errors

4. **Player needs to rejoin:**
   - Have player disconnect and reconnect
   - Full skin sync happens on rejoin

---

### ❌ Nickname reverts after rejoin
**Nickname works but disappears when player disconnects/rejoins**

**Cause:** Config file issue or SkinsRestorer disconnection

**Solutions:**

1. **Check config.yml:**
   ```yaml
   settings:
     custom-advancements: true
     global-tab-complete: true
   nicks: {}
   ```

2. **Check nicks section:**
   - If `nicks: {}` is empty, nicknames won't persist
   - Verify after setting a nickname

3. **Restart SkinsRestorer:**
   ```
   /skins reload
   ```

4. **Check file permissions:**
   - Ensure `plugins/HrdaNick/` has write permissions
   - Plugin needs to save data

5. **Reload plugin:**
   ```
   /nick reload
   ```

---

### ❌ Other players can't see the nickname
**Your nickname works but others don't see it**

**Cause:** Network sync issue

**Solutions:**

1. **Player needs to rejoin:**
   - Have the player disconnect/reconnect
   - Full sync happens on rejoin

2. **Check global-tab-complete setting:**
   ```yaml
   global-tab-complete: true
   ```
   Make sure this is `true`

3. **Check ProtocolLib:**
   - Update to latest version
   - Restart server

4. **Other players rejoin:**
   - Have other players rejoin to see changes

---

## Permission Issues

### ❌ Operators can't use commands
**Error even though player is op (/op)**

**Cause:** Using ops instead of permission plugin

**Solution:**
- Use a proper permission plugin (LuckPerms, PermissionsEx)
- Or make sure op has all permissions:
  ```bash
  /op PlayerName
  ```

See [Permissions](Permissions) page for setup.

---

### ❌ Group permissions not working
**Player is in group but doesn't have permission**

**Causes & Solutions:**

1. **Permission plugin not recognizing group:**
   - Reload permission plugin
   - Check player is actually in group:
     - LuckPerms: `/lp user PlayerName parent info`
     - PermissionsEx: `/pex user PlayerName groups`

2. **Inheritance not set up:**
   - Check group inheritance
   - Reload permission plugin

3. **Player needs to rejoin:**
   - Have player disconnect/reconnect
   - Permissions cache is refreshed on join

4. **Check permission syntax:**
   - Should be: `hrdanick.use` (not `hrdanick-use` or `hrdanick_use`)

---

### ❌ Admin commands not working
**Can't use `/nick set` even as admin**

**Solution:**
1. Make sure you have `hrdanick.admin` permission
2. Check syntax is correct:
   ```bash
   /nick set PlayerName NewNickname
   ```
3. Make sure target player exists
4. Reload permissions:
   ```bash
   /nick reload
   ```

---

## Tab List & Display Issues

### ❌ Tab list shows wrong names
**TAB key shows original names instead of nicknames**

**Cause:** `global-tab-complete` is false

**Solution:**
1. Edit `plugins/HrdaNick/config.yml`
2. Change:
   ```yaml
   global-tab-complete: false
   ```
   To:
   ```yaml
   global-tab-complete: true
   ```
3. Run `/nick reload`
4. Have players rejoin

---

### ❌ Advancements show original name
**When player gets advancement, it shows real name not nickname**

**Cause:** Settings configured that way

**Solutions:**

1. **Check config setting:**
   ```yaml
   custom-advancements: true
   ```
   Should be `true` if you want nicknames in advancements

2. **Check game rule:**
   ```bash
   /gamerule announceAdvancements false
   ```
   Set to `false` to hide advancement messages

3. **Edit and reload:**
   - Edit `config.yml`
   - Run `/nick reload`
   - Have players rejoin

---

## Server Performance

### ⚠️ Server lagging after installing HrdaNick
**Server TPS dropped after plugin installation**

**Causes & Solutions:**

1. **Too many ProtocolLib plugins:**
   - ProtocolLib can cause lag if multiple plugins use it
   - Check what other plugins use ProtocolLib
   - Consider alternatives or optimize

2. **Many players with nicknames:**
   - Large servers with lots of nicks use more resources
   - Normal amount shouldn't cause issues

3. **SkinsRestorer lag:**
   - Downloading skins can cause network lag
   - Normal after first use

4. **Check server performance:**
   ```bash
   /perf
   ```
   See which plugins use most resources

---

## Data & Storage Issues

### ❌ Nicknames deleted after restart
**All nicknames are gone after server restart**

**Cause:** Data file issue or config reset

**Solutions:**

1. **Check config.yml exists:**
   ```
   plugins/HrdaNick/config.yml
   ```

2. **Check nicks section:**
   - If empty `nicks: {}` after restarting, that's normal
   - Nicknames persist in memory during session

3. **Check file permissions:**
   - Ensure server can write to plugins folder
   - Run server with proper permissions

4. **Restore from backup:**
   - If you have backup of config.yml, restore it

---

### ❌ config.yml is corrupted
**Error when loading plugin about YAML**

**Solution:**
1. Stop server
2. Delete `plugins/HrdaNick/config.yml`
3. Start server
4. Plugin regenerates fresh config.yml
5. Reconfigure if needed

---

## Advanced Troubleshooting

### Check Plugin Load Order
Some plugins may conflict. Check load order:

```bash
/plugins
```

Order should be:
1. ProtocolLib (first)
2. SkinsRestorer
3. NickAPI
4. HrdaNick (last)

If not, restart server.

---

### Enable Debug Mode
To get more info when troubleshooting:

1. Edit `config.yml`
2. Add (if option exists):
   ```yaml
   debug: true
   ```
3. Run `/nick reload`
4. Check console for detailed logs

---

### Check Console Logs
Always check server console for error messages:

```bash
# Linux/Mac
tail -f logs/latest.log | grep HrdaNick

# Windows
# Open logs/latest.log in text editor
# Search for "HrdaNick"
```

---

## Still Not Working?

If you've tried everything:

1. **Get help on Modrinth:**
   - Go to [HrdaNick Modrinth page](https://modrinth.com/plugin/hrdanick)
   - Check comments/discussions
   - Report issue if not found

2. **Contact Discord:**
   - [Your Discord Server Link]

3. **Provide information:**
   - Your Minecraft version
   - Your server software (Spigot/Paper)
   - All installed plugins
   - Full error message from console
   - Your config.yml

4. **Check [FAQ](FAQ):**
   - Your question might be there

---

**Still need help?** Check [FAQ](FAQ) or contact support!

**Last Updated:** 2026-02-22