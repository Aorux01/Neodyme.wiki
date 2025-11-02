# 🎮 Command System

Neodyme features a comprehensive command system that allows server administrators to manage and monitor the server in real-time through the console.

## 📖 Command List

### 🔍 Server Information Commands

#### `/help [page]`
Displays all available commands with pagination.
```bash
/help      # Show first page of commands
/help 2    # Show second page
```

#### `/uptime`
Shows how long the server has been running.
```bash
/uptime
# Output: Server Uptime: 2h 15m 30s
```

#### `/memory`
Displays current memory usage.
```bash
/memory
# Output: Memory usage: 245MB
```

#### `/version`
Shows the current Neodyme version.
```bash
/version
# Output: Neodyme Version: 1.0.1
```

### ⚙️ Server Management Commands

#### `/reload`
Reloads the server configuration without restarting.
```bash
/reload
# Output: Configuration reloaded successfully
```

#### `/stop`
Gracefully shuts down the server.
```bash
/stop
# Output: Shutting down server...
```

#### `/clear`
Clears the console and displays the Neodyme banner.
```bash
/clear
```

### 🔌 Plugin Management Commands

#### `/plugins list`
Lists all loaded plugins with their versions.
```bash
/plugins list
# Output: Loaded plugins (3):
#          - WelcomePlugin v1.0.0
#          - DiscordIntegration v2.1.0
```

#### `/plugins load <pluginName|all>`
Loads a specific plugin or all plugins.
```bash
/plugins load WelcomePlugin    # Load single plugin
/plugins load all              # Load all plugins
```

#### `/plugins unload <pluginName|all>`
Unloads a specific plugin or all plugins.
```bash
/plugins unload WelcomePlugin  # Unload single plugin
/plugins unload all            # Unload all plugins
```

#### `/plugins reload <pluginName|all>`
Reloads a specific plugin or all plugins.
```bash
/plugins reload WelcomePlugin  # Reload single plugin
/plugins reload all            # Reload all plugins
```

#### `/plugins help`
Shows plugin command usage.
```bash
/plugins help
```

### 👥 Account Management Commands

#### `/createaccount <email> <password> <displayName>`
Creates a new player account.
```bash
/createaccount player@example.com password123 "Cool Player"
# Output: Account created successfully!
#          Email: player@example.com
#          Display Name: Cool Player
#          Account ID: abc123...
```

#### `/op <enable|disable> <email|accountId>`
Grants or removes administrator privileges.
```bash
/op enable player@example.com    # Make player admin
/op disable abc123...            # Remove admin rights
```

#### `/admin <username> <add|remove>`
Alternative command for managing admin rights by username.
```bash
/admin "Cool Player" add     # Make player admin
/admin "Cool Player" remove  # Remove admin rights
```

### 🛍️ Shop Management Commands

#### `/shop rotate`
Forces immediate shop rotation.
```bash
/shop rotate
# Output: Shop has been rotated successfully!
```

#### `/shop info`
Shows current shop items and statistics.
```bash
/shop info
# Output: Current shop contains 25 items:
#          Daily items: 12
#          Featured items: 13
```

#### `/shop status`
Displays shop rotation timing information.
```bash
/shop status
# Output: Last rotation: 2024-01-15 14:30:00
#          Next rotation: 2024-01-16 00:00:00
#          Time until next rotation: 9h 30m
```

### 🚫 Ban Management Commands

#### `/ban <username> <reason> [duration]`
Bans a player with optional duration.
```bash
/ban "BadPlayer" "Cheating"           # Permanent ban
/ban "ToxicPlayer" "Harassment" "7d"  # 7-day ban
/ban "Spammer" "Spamming" "2h"        # 2-hour ban
```

#### `/unban <username>`
Unbans a previously banned player.
```bash
/unban "BadPlayer"
# Output: Player "BadPlayer" has been unbanned
```

#### `/baninfo <username>`
Shows detailed ban information for a player.
```bash
/baninfo "BadPlayer"
# Output: Ban information for "BadPlayer":
#          Account ID: abc123...
#          Banned: YES
#          Banned at: 2024-01-15 10:30:00
#          Expires: PERMANENT
#          Reasons: Cheating
```

### 👤 Player Information Commands

#### `/player <username>`
Displays comprehensive information about a player.
```bash
/player "Cool Player"
# Output: Player information for "Cool Player":
#          Account ID: abc123...
#          Email: player@example.com
#          Admin: YES
#          Banned: NO
#          V-Bucks: 1500
#          Last login: 2024-01-15 14:25:00
#          Created: 2024-01-10 09:15:00
```

### 💾 Backup Management Commands

#### `/backup create`
Creates a manual database backup.
```bash
/backup create
# Output: Backup created: backup-20240115-143000 (15 files, 45.2 MB)
```

#### `/backup list`
Lists all available backups.
```bash
/backup list
# Output: Found 3 backup(s):
#          1. backup-20240115-143000 (LATEST)
#             Size: 45.2 MB | Files: 15 | Date: 2024-01-15 14:30:00
```

#### `/backup stats`
Shows backup system statistics.
```bash
/backup stats
# Output: Backup Statistics:
#          - Total backups: 3
#          - Total size: 120.5 MB
#          - Backup expiry: 7 days
#          - Auto backup interval: 60 minutes
```

#### `/backup restore <backup-name>`
Restores a backup (requires confirmation).
```bash
/backup restore backup-20240115-143000
# Then confirm with: /confirm restore
```

#### `/backup delete <backup-name>`
Deletes a backup (requires confirmation).
```bash
/backup delete backup-20240110-090000
# Then confirm with: /confirm delete
```

#### `/backup cleanup`
Forces cleanup of old backups based on expiry settings.
```bash
/backup cleanup
# Output: Backup cleanup completed
```

### ✅ Confirmation Commands

#### `/confirm <restore|delete>`
Confirms pending backup operations.
```bash
/confirm restore    # Confirm backup restoration
/confirm delete     # Confirm backup deletion
```

#### `/cancel`
Cancels any pending operations.
```bash
/cancel
# Output: Cancelled pending restore: backup-20240115-143000
```

## 🎯 Usage Tips

### Command Auto-completion
The command system supports partial matching:
```bash
/pl list        # Same as /plugins list
/ba create      # Same as /backup create
```

### Color-coded Output
- ✅ **Green**: Success messages
- ℹ️ **Blue**: Information messages  
- ⚠️ **Yellow**: Warning messages
- ❌ **Red**: Error messages
- 🎨 **Cyan**: Command syntax and important values

### Safe Operations
- Backup operations require explicit confirmation
- Plugin reloading maintains state where possible
- All commands include error handling and validation

## 🔧 Advanced Usage

### Monitoring Server Health
```bash
# Quick health check
/uptime
/memory
/version
```

### Routine Maintenance
```bash
# Daily maintenance routine
/backup create
/plugins reload all
/shop rotate
```

### Player Management Workflow
```bash
# Investigate player
/player "SuspiciousPlayer"

# If needed, take action
/ban "SuspiciousPlayer" "Suspicious activity" "1d"

# Verify action
/baninfo "SuspiciousPlayer"
```

## 🚨 Troubleshooting

### Command Not Found
- Check spelling and case sensitivity
- Use `/help` to see all available commands
- Ensure you're using the correct syntax

### Permission Issues
- Some commands may require admin privileges
- Use `/op` command to grant admin rights if needed

### Operation Failures
- Check server logs for detailed error messages
- Verify database connectivity for account-related commands
- Ensure sufficient disk space for backup operations

## 📝 Notes

- All commands are executed in real-time and affect the running server
- Most commands provide immediate feedback with color-coded responses
- Critical operations (like backup restore) require confirmation for safety
- The command system is designed to be intuitive and developer-friendly

**The command system provides complete server management without needing to restart or modify configuration files manually!** 🎉