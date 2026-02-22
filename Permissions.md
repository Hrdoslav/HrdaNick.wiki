# Permissions 🔐

Complete guide to HrdaNick permission nodes for your permission plugin (LuckPerms, PermissionsEx, etc.).

## Permission Nodes Overview

| Permission | Description | Default |
|-----------|-------------|---------|
| `hrdanick.use` | Allows player to change own nickname | User |
| `hrdanick.admin` | Allows admin commands (set, reset others) | Admin |
| `hrdanick.list` | Allows listing all nicked players | User |
| `hrdanick.help` | Allows viewing help message | User |
| `hrdanick.reload` | Allows reloading configuration | Admin |
| `hrdanick.*` | Grants all HrdaNick permissions | Admin |

---

## Permission Details

### `hrdanick.use`
Allows players to change their own nickname.

**Grants Access To:**
- `/nick <nickname>` - Change your own nickname
- `/nick reset` - Reset your own nickname

**Default Level:** Regular User

**Example in LuckPerms:**
```
/lp user PlayerName permission set hrdanick.use true
```

---

### `hrdanick.admin`
Allows admin commands for managing other players' nicknames.

**Grants Access To:**
- `/nick set <player> <nickname>` - Change other players' nicknames
- `/nick reset <player|@a>` - Reset other players' nicknames
- `/nick resetall` - Clear all nicknames permanently
- `/nick reload` - Reload plugin configuration

**Default Level:** Admin/Moderator

**Example in LuckPerms:**
```
/lp user PlayerName permission set hrdanick.admin true
```

---

### `hrdanick.list`
Allows viewing the list of all players with active nicknames.

**Grants Access To:**
- `/nick list` - View all nicked players

**Default Level:** Regular User

**Example in LuckPerms:**
```
/lp user PlayerName permission set hrdanick.list true
```

---

### `hrdanick.help`
Allows viewing the help message.

**Grants Access To:**
- `/nick help` - Display help menu

**Default Level:** Regular User

**Example in LuckPerms:**
```
/lp user PlayerName permission set hrdanick.help true
```

---

### `hrdanick.reload`
Allows reloading the plugin configuration without restart.

**Grants Access To:**
- `/nick reload` - Reload configuration

**Default Level:** Admin

**Example in LuckPerms:**
```
/lp user PlayerName permission set hrdanick.reload true
```

---

### `hrdanick.*`
Wildcard permission that grants ALL HrdaNick permissions.

**Grants Access To:**
- All commands
- All features

**Default Level:** Admin/Owner

**Example in LuckPerms:**
```
/lp user PlayerName permission set hrdanick.* true
```

---

## Setup by Permission Plugin

### LuckPerms Setup

#### Option 1: Grant Individual Permissions

```bash
# Give player basic nick access
/lp user PlayerName permission set hrdanick.use true

# Give admin full access
/lp user AdminName permission set hrdanick.* true

# Create a group with nick permissions
/lp group member permission set hrdanick.use true
/lp group member permission set hrdanick.list true

# Add user to group
/lp user PlayerName parent add member
```

#### Option 2: Use Groups

```bash
# Create groups
/lp group user create
/lp group admin create

# Grant permissions to groups
/lp group user permission set hrdanick.use true
/lp group user permission set hrdanick.list true
/lp group user permission set hrdanick.help true

/lp group admin permission set hrdanick.* true

# Add players to groups
/lp user PlayerName parent add user
/lp user AdminName parent add admin
```

---

### PermissionsEx Setup

#### Using permission.yml

```yaml
groups:
  user:
    permissions:
      - hrdanick.use
      - hrdanick.list
      - hrdanick.help
  
  admin:
    permissions:
      - hrdanick.*

users:
  PlayerName:
    group: user
  
  AdminName:
    group: admin
```

#### Using Commands

```bash
# Grant permission to user
/pex user PlayerName add hrdanick.use

# Grant permission to group
/pex group admin add hrdanick.*
```

---

### Essentials GroupManager Setup

Edit `groupmanager/groups.yml`:

```yaml
groups:
  User:
    default: true
    permissions:
      - hrdanick.use
      - hrdanick.list
      - hrdanick.help
  
  Admin:
    inheritance:
    - User
    permissions:
      - hrdanick.admin
      - hrdanick.reload
      - hrdanick.*
```

---

### Vault Permission

If using Vault with your permission plugin:

```bash
# Give user permission
/permission user PlayerName addperm hrdanick.use

# Give group permission
/permission group admin addperm hrdanick.*
```

---

## Default Permission Setup (No Plugin)

If you don't have a permission plugin, use operators:

```bash
# Make someone an operator (gets all permissions)
/op PlayerName

# Remove operator status
/deop PlayerName
```

> ⚠️ **Note:** Without a permission plugin, there's no granular control. Everyone is either an op (has everything) or a regular player (has nothing).

---

## Permission Hierarchy Suggestion

### Recommended Setup:

```
Owner/Admin
├─ hrdanick.* (all permissions)

Moderator
├─ hrdanick.use
├─ hrdanick.admin
├─ hrdanick.list
├─ hrdanick.help
├─ hrdanick.reload

Member/User
├─ hrdanick.use
├─ hrdanick.list
├─ hrdanick.help

Guest
├─ hrdanick.help (view help only)
```

---

## Role-Based Permission Examples

### Example 1: Fun Events Manager

```bash
/lp user EventManager permission set hrdanick.admin true
# Allows them to nick all players for events
/lp user EventManager permission set hrdanick.list true
# Can see who's nicked
```

### Example 2: Roleplay Server

```bash
/lp group roleplayer permission set hrdanick.use true
# Everyone can change own nickname
/lp group admin permission set hrdanick.* true
# Admins manage everyone
```

### Example 3: Roleplay Restrict (No Admin Nick Change)

```bash
/lp group user permission set hrdanick.use true
/lp group user permission set hrdanick.list true
# Users can only change themselves
# Admins cannot change others
```

---

## Troubleshooting Permissions

### ❌ "You don't have permission"
**Solution:** 
- Check player has correct permission
- Verify permission plugin is loaded
- Run `/perms` or equivalent to see current permissions
- Reload permission plugin config

### ❌ "Ops can't use /nick commands"
**Solution:**
- Use a proper permission plugin instead of ops
- Or check that ops have `hrdanick.*` access

### ❌ "Group permissions not working"
**Solution:**
- Reload permission plugin
- Check group inheritance
- Verify player is actually in the group

### ❌ "Permission changed but still denied"
**Solution:**
- Have the player rejoin the server
- Run plugin reload: `/nick reload`
- Check permission plugin logs

---

## Best Practices

✅ **DO:**
- Use groups for easier management
- Give `hrdanick.use` to all players for fun
- Restrict `hrdanick.admin` to trusted staff only
- Use inheritance to avoid duplication

❌ **DON'T:**
- Give `hrdanick.*` to all players
- Mix up `hrdanick.use` and `hrdanick.admin`
- Use ops instead of a permission plugin
- Forget to reload permissions after changes

---

## Permission Wildcard

HrdaNick supports wildcard permissions:

```bash
# All permissions
hrdanick.*

# All admin permissions (if configured)
hrdanick.admin.*
```

---

**Need help?** Check [Troubleshooting](Troubleshooting) or [FAQ](FAQ)

**Last Updated:** 2026-02-22