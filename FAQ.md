# FAQ ❓

Frequently Asked Questions about HrdaNick.

---

## General Questions

### Q: What is HrdaNick?
**A:** HrdaNick is a Minecraft Spigot/Paper plugin that allows players to change their nickname and skin simultaneously with a single command. Perfect for roleplay servers, events, and fun.

---

### Q: Do I need any other plugins?
**A:** Yes, HrdaNick requires three dependencies:
- **SkinsRestorer** - For skin management
- **ProtocolLib** - For network communication
- **NickAPI** - For nickname functionality

Install these first before HrdaNick.

---

### Q: Which Minecraft versions does HrdaNick support?
**A:** HrdaNick supports:
- **Minecraft:** 1.20 - 1.21.11
- **Server Software:** Spigot, Paper, Bukkit

---

### Q: Can I use HrdaNick on my server?
**A:** Yes! HrdaNick works on any Spigot, Paper, or Bukkit server running Minecraft 1.20 or newer.

---

### Q: Is HrdaNick free?
**A:** Yes! HrdaNick is completely free and open-source.

---

## Installation & Setup

### Q: Where do I download HrdaNick?
**A:** Download from [Modrinth](https://modrinth.com/plugin/hrdanick):
1. Go to the Modrinth page
2. Click "Download" button
3. Select your Minecraft version
4. Download the .jar file

---

### Q: How do I install HrdaNick?
**A:** Follow these steps:
1. Stop your server
2. Place `HrdaNick.jar` in `plugins/` folder
3. Restart server
4. Plugin creates config automatically
5. Done! Run `/nick help`

See [Installation Guide](Installation-Guide) for detailed instructions.

---

### Q: Do I need to configure anything?
**A:** No! HrdaNick works out of the box with default settings. You only need to:
1. Install dependencies
2. Install HrdaNick
3. Restart server
4. Set game rule: `/gamerule announceAdvancements false`

Optional configuration at [Configuration](Configuration) page.

---

### Q: What's the game rule for?
**A:** Run `/gamerule announceAdvancements false` to prevent double advancement announcements. Otherwise, advancements will announce twice (once with real name, once with nickname).

---

## Usage Questions

### Q: How do I change my nickname?
**A:** Simple! Just run:
```
/nick YourNickname
```

Your nickname and skin change immediately!

---

### Q: Can I have any nickname I want?
**A:** Almost! Nicknames have these limits:
- Maximum 16 characters (standard Minecraft name length)
- Should follow Minecraft naming rules
- Some special characters may not work
- Skin must exist (not all names have skins)

---

### Q: How do I reset my nickname?
**A:** Run:
```
/nick reset
```

Your name and skin return to original.

---

### Q: Can admins change my nickname?
**A:** Yes! Admins with `hrdanick.admin` permission can:
```
/nick set YourName NewNickname
/nick reset YourName
```

But they need permission - see [Permissions](Permissions).

---

### Q: What if I don't see my nickname after changing it?
**A:** Try these solutions:
1. Disconnect and rejoin the server
2. Ask other players if they see it
3. Check [Troubleshooting](Troubleshooting) page
4. Run `/nick reload`

---

### Q: Can I see who's using a nickname?
**A:** Yes! Run:
```
/nick list
```

Shows all players with active nicknames.

---

### Q: How do I list all available skins?
**A:** HrdaNick doesn't have a skin list. Skins come from player usernames:
```
/nick Steve       # Uses "Steve" skin
/nick Alex        # Uses "Alex" skin
/nick Notch       # Uses "Notch" skin
```

Not all names have skins available.

---

## Permissions

### Q: How do I give players permission to use /nick?
**A:** Use a permission plugin like LuckPerms:
```
/lp user PlayerName permission set hrdanick.use true
```

See [Permissions](Permissions) page for full setup.

---

### Q: What's the difference between hrdanick.use and hrdanick.admin?
**A:**
- **hrdanick.use** - Change your own nickname
- **hrdanick.admin** - Change others' nicknames + admin commands

---

### Q: Can I give all permissions at once?
**A:** Yes! Use the wildcard:
```
/lp user PlayerName permission set hrdanick.* true
```

This grants all HrdaNick permissions.

---

### Q: Do I need a permission plugin?
**A:** You can use ops (`/op`), but a permission plugin (LuckPerms) is much better:
- **Ops:** All or nothing
- **Permission Plugin:** Granular control per command

Recommended: Use LuckPerms.

---

### Q: Why does the command still not work after giving permission?
**A:** Try these:
1. Have the player rejoin server
2. Run `/nick reload`
3. Check permission plugin is loaded: `/plugins`
4. Verify spelling: `hrdanick.use` (not `hrdanick-use`)

See [Troubleshooting](Troubleshooting) for more.

---

## Configuration

### Q: Where is the config file?
**A:** Located at:
```
plugins/HrdaNick/config.yml
```

---

### Q: What does custom-advancements do?
**A:**
- **true** - Advancements show with nickname
- **false** - Advancements show with real name

Default is `true`.

---

### Q: What does global-tab-complete do?
**A:**
- **true** - TAB list shows nicknames
- **false** - TAB list shows real names

Default is `true`.

---

### Q: How do I reload the config?
**A:** After editing `config.yml`, run:
```
/nick reload
```

No server restart needed!

---

### Q: Can I edit the config while server is running?
**A:** Not recommended, but you can:
1. Edit `config.yml`
2. Run `/nick reload`
3. Changes apply immediately

Better to stop server, edit, then restart.

---

## Troubleshooting

### Q: My nickname won't change. What do I do?
**A:** Check these things:
1. Do you have `hrdanick.use` permission?
2. Is SkinsRestorer installed?
3. Is the nickname valid? (max 16 chars)
4. Are dependencies installed?

See [Troubleshooting](Troubleshooting) page for full guide.

---

### Q: The plugin says "command not found"
**A:** This means:
1. Plugin didn't load
2. You're not typing it right
3. Check `/plugins` to see if HrdaNick is listed

See [Troubleshooting](Troubleshooting) page.

---

### Q: My server lags after installing HrdaNick
**A:** HrdaNick is lightweight. Lag might be from:
1. ProtocolLib (used by other plugins too)
2. SkinsRestorer downloading skins
3. Too many plugins conflicting

See [Troubleshooting](Troubleshooting) page.

---

### Q: Nicknames disappear after restart
**A:** This might be:
1. Normal - nicknames are session-based
2. Config issue - check `config.yml`
3. Permissions issue - check file permissions

See [Troubleshooting](Troubleshooting) page.

---

### Q: Other players can't see my nickname
**A:** Have them:
1. Disconnect and rejoin
2. Check `global-tab-complete: true` in config
3. Update ProtocolLib

See [Troubleshooting](Troubleshooting) page.

---

## Features & Customization

### Q: Can I ban certain nicknames?
**A:** Not built-in, but you could:
1. Use a chat plugin to block names
2. Manually reset unwanted nicknames
3. Set permission only for trusted players

---

### Q: Can I make nicknames permanent?
**A:** HrdaNick stores nicknames during server session. Persistent storage would need a database integration (not currently supported).

---

### Q: Can players use color codes in nicknames?
**A:** Not by default. HrdaNick uses actual Minecraft usernames for skins, so color codes wouldn't work.

---

### Q: Can I customize the /nick command?
**A:** Not built-in. Command is always `/nick`. Use a command alias plugin if needed.

---

### Q: Does HrdaNick work with other nick plugins?
**A:** Not recommended. Having multiple nick plugins can:
1. Cause conflicts
2. Create duplicate nicknames
3. Break skin syncing

Use only HrdaNick.

---

## Support & Contact

### Q: Where can I report bugs?
**A:** Report bugs at:
1. [Modrinth Page](https://modrinth.com/plugin/hrdanick) - Comments section
2. Discord - [Your Discord Link]
3. GitHub Issues - Coming soon

---

### Q: Where can I suggest features?
**A:** Suggest features at:
1. [Modrinth Page](https://modrinth.com/plugin/hrdanick)
2. Discord - [Your Discord Link]
3. GitHub Discussions - Coming soon

---

### Q: Can I contribute to HrdaNick?
**A:** Yes! See [CONTRIBUTING](../CONTRIBUTING.md) file for guidelines.

---

### Q: Who made HrdaNick?
**A:** HrdaNick is developed by **Hrdoslav**

---

## Advanced Questions

### Q: Can I use HrdaNick on a network (BungeeCord/Velocity)?
**A:** Not officially supported yet, but might work:
1. Install on each server
2. Use shared database (if added)
3. Sync between servers manually

Contact developer for support.

---

### Q: Can I integrate HrdaNick with my web interface?
**A:** Not currently. API might be added in future updates.

---

### Q: Does HrdaNick work with custom skins?
**A:** HrdaNick uses SkinsRestorer for skins. If a username has a custom skin on SkinsRestorer, it will work.

---

### Q: Can I disable HrdaNick for specific worlds?
**A:** Not built-in, but you could:
1. Manage permissions per-world
2. Use permission plugin world-specific perms
3. Contact developer for feature request

---

## Security & Privacy

### Q: Is my data safe?
**A:** Yes! HrdaNick:
- Only stores nickname data locally
- Doesn't send data anywhere
- Doesn't track players
- Respects player privacy

---

### Q: Can players abuse nicknames?
**A:** Potentially. To prevent abuse:
1. Restrict `hrdanick.use` to trusted players
2. Monitor `/nick list` for suspicious activity
3. Use `hrdanick.admin` only for staff
4. Set rules about acceptable nicknames

---

### Q: Does HrdaNick require permissions to run?
**A:** HrdaNick respects permission plugins:
- Without plugin: Only ops can use it
- With plugin: Granular control

See [Permissions](Permissions) page.

---

## Still Have Questions?

- 📖 Check the [Installation Guide](Installation-Guide)
- 🎮 See [Commands](Commands) for usage
- ⚙️ Visit [Configuration](Configuration) for settings
- 🔐 Read [Permissions](Permissions) for access control
- 🔧 Use [Troubleshooting](Troubleshooting) for problems
- 💬 Contact on Discord: [[Your Discord Link](https://discord.com/invite/TAfvqj2HBV)]

---

**Last Updated:** 2026-02-22