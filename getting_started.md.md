# 🚀 Getting Started

Welcome to the Neodyme getting started guide! This page will walk you through installing and configuring your Fortnite backend server.

## 📋 Prerequisites

Before you begin, make sure you have installed:

- **Node.js** (version 16 or higher)
- **Git** (to clone the repository)

*Optional depending on your database configuration:*
- MongoDB (if using MongoDB)
- PostgreSQL (if using PostgreSQL)
- MySQL (if using MySQL)

## ⚡ Quick Installation

### Method 1: Batch File (Recommended for Windows)
```bash
# Simply double-click:
install_packages.bat (only required once)
start.bat
```

### Method 2: Command Line
```bash
node server.js
```

## ⚙️ Server Configuration

The server is primarily configured via the `server.properties` file. Here's a detailed explanation of each configuration section:

### 🔧 Server Settings
```properties
# Network port where the server will listen for incoming connections
port=3551

# Current version of your Neodyme backend installation
version=1.1.0

# API version
apiVersion=1.1

# When true, allows clients with any game version to connect
# When false, forces clients to use the specific version below
customVersion=true

# Specific Fortnite game version required if customVersion is false
fnVersion=3.50
```

### 🐞 Debug Settings
```properties
# Enable general debug mode - shows basic server operations and errors
debug=true

# Log all incoming client requests to console (can be verbose)
debugRequests=false

# Log all server responses sent to clients (can be very verbose)
debugResponses=false

# Log client IP addresses in console (privacy consideration)
debugIps=false
```

### 🎮 Feature Toggles
```properties
# Enable or disable the plugin system for extending server functionality
plugins=true

# Automatically rotate shop items on a daily schedule
autoShopRotation=true

# Enable XMPP protocol for real-time chat and presence features
xmppEnable=true

# Port for XMPP connections (typically 80, 5222, or 443)
xmppPort=80

# XMPP domain for authentication
xmppDomain=prod.ol.epicgames.com

# Enable web-based admin interface for server management
webInterface=true
```

### 🗄️ Database Configuration
```properties
# Storage type: json, sqlite, mongodb, mysql, postgresql
# JSON: File-based, no setup required, good for development
# SQLite: Single-file database, good balance of performance & simplicity
# MongoDB: Document database, good for production with high scalability
# MySQL/PostgreSQL: Traditional relational databases, enterprise features
databaseType=json

# Connection path or file location for the database
databasePath=data/

# Log all database queries to console (useful for debugging)
databaseLogging=false

# Automatically create backup copies of the database
databaseBackup=true

# How often to create backups (in minutes)
databaseBackupInterval=60

# How long to keep backup files before automatic deletion (0 = keep forever)
databaseBackupExpiryDays=7

# Format JSON database files for human readability (adds whitespace)
getJsonSpacing=true

# SQLite journaling mode: WAL (Write-Ahead Logging) provides better concurrency
sqliteJournalMode=WAL
```

### 🔐 Security Settings
```properties
# Protect against DDoS and abuse by limiting request rates
rateLimiting=true

# Maximum API calls allowed per minute from a single IP address
maxRequestsPerMinute=100

# Allow cross-origin requests from web browsers
corsEnabled=true

# Compress HTTP responses to reduce bandwidth usage
compressionEnable=true

# Add security headers to protect against common web vulnerabilities
helmetEnable=true

# Required when running behind reverse proxy (nginx, Apache, etc.)
trustProxy=true

# Maximum size for request bodies (prevents memory exhaustion attacks)
limitBodySize=50mb
```

### 🔑 Authentication Settings
```properties
# SECURITY CRITICAL: Secret key for signing JWT tokens
# CHANGE THIS IN PRODUCTION to a long, random string
jwtSecret=your-super-secret-key-change-this-in-production

# How long access tokens remain valid (shorter = more secure)
accessTokenExpiryHours=8

# How long exchange tokens remain valid (used for token swapping)
exchangeTokenExpiryMinutes=5

# How long refresh tokens remain valid (longer for better user experience)
refreshTokenExpiryDays=30

# Maximum number of simultaneous sessions per user account
maxSessionsPerAccount=5

# Allow users to be logged in on multiple devices simultaneously
allowMultipleSessions=true
```

### 🎪 Events System
```properties
# Master switch for all in-game events
bEnableAllEvents=true
bAllSTWEventsActivated=true

# Individual event toggles - set to true to activate specific events
bEnableGeodeEvent=false
geodeEventStartDate=2020-01-01T00:00:00.000Z

bEnableCrackInTheSky=false

bEnableS4OddityPrecursor=false
bEnableS4OddityExecution=false
S4OddityEventStartDate=2020-01-01T00:00:00.000Z
S4OddityEventsInterval=0

bEnableS5OddityPrecursor=false
S5OddityPrecursorDate=2020-01-01T00:00:00.000Z
bEnableS5OddityExecution=false
S5OddityExecutionDate=2020-01-01T00:00:00.000Z

bEnableCubeLightning=false
cubeSpawnDate=2020-01-01T00:00:00.000Z

bEnableBlockbusterRiskyEvent=false

bEnableCubeLake=false
cubeLakeDate=2020-01-01T00:00:00.000Z
```

### 🎯 Game Server Integration
```properties
# Secret key for authenticating game servers (change in production)
gameServerSecret=your-gameserver-secret-key-change-this

# How often game servers must check in (in seconds)
gameServerHeartbeatInterval=30

# How long before unresponsive game servers are considered offline
gameServerTimeout=120
```

### 🎮 Profile Configuration
```properties
# Grant founder's packs to all accounts
bGrantFoundersPacks=false

# Mark all seasonal quests as completed
bCompletedSeasonalQuests=false

# Enable all Save The World events for profiles
bAllSTWEventsActivated=false
```

### 🏢 Server Capacity & Waiting Room
```properties
# Maximum number of players connected simultaneously to the server
maxPlayers=10000

# WaitingRoom activation threshold (percentage)
waitingRoomThreshold=80

# WaitingRoom delays (percentage: minutes)
# If waitingRoomThreshold is 80 and this value is 2,
# then at 81% capacity, players wait 2 minutes. 82% = 4 minutes, etc.
waitingRoom_1=2
```

### 🔧 Maintenance Mode
```properties
# When true, blocks all client connections and shows maintenance message
maintenanceMode=false

# Message displayed to users during maintenance
maintenanceMessage=The server is currently under maintenance. Please try again later.

# Estimated completion time for maintenance (ISO 8601 format)
maintenanceEstimatedDowntime=2025-10-27T15:00:00Z
```

## 📁 Content Configuration (config/ folder)

### 🎮 XP System (`xp_config.json`)
Configure the experience and leveling system for Battle Pass progression:

```json
{
  "maxLevel": 100,
  "xpPerLevel": 80000,
  "bookXpPerLevel": 1,
  "bookXpRequiredForStar": 10,
  "xpRewards": {
    "kill": 300,
    "elimination": 300,
    "assist": 150,
    "revive": 500,
    "reboot": 800,
    "chestOpen": 125,
    "ammoBoxOpen": 75,
    "supplyDrop": 500,
    "medalBronze": 500,
    "medalSilver": 1000,
    "medalGold": 2000,
    "medalPunchcard": 14000,
    "win": 3000,
    "top10": 1000,
    "top25": 500,
    "survivalMinute": 170,
    "damageDealt": 1
  }
}
```

**Configuration details:**
- `maxLevel`: Maximum Battle Pass level (default: 100)
- `xpPerLevel`: XP required to advance one level (default: 80,000)
- `bookXpPerLevel`: Book XP awarded per level (default: 1)
- `bookXpRequiredForStar`: Book XP needed for one Battle Star (default: 10)
- `xpRewards`: XP amounts awarded for various in-game actions

### 🛍️ Shop System (`shop_config.json`)
Configure automatic item shop rotation and filtering:

```json
{
  "shopRotationTime": "00:00",
  "shopDailyItemsCount": 6,
  "shopFeaturedItemsCount": 8,
  "shopChapterLimit": 5,
  "shopSeasonLimit": "REMIX",
  "shopExcludedItems": []
}
```

**Configuration details:**
- `shopRotationTime`: Daily rotation time in UTC (format: "HH:MM")
- `shopDailyItemsCount`: Number of items in the daily section (default: 6)
- `shopFeaturedItemsCount`: Number of items in the featured section (default: 8)
- `shopChapterLimit`: Maximum chapter number for shop items (default: 5)
- `shopSeasonLimit`: Maximum season identifier for shop items (e.g., "REMIX")
- `shopExcludedItems`: Array of item IDs to exclude from shop rotation

**Note:** These settings work in conjunction with `autoShopRotation=true` in `server.properties`.

### 🎮 Game Servers (`gameserver_lists.json`)
Configure available game servers by region and mode. The file contains:

**Regional configuration:**
- Server locations (NAE, NAW, EU, ASIA, OCE, BR, ME)
- Ping URLs for latency testing
- Individual server definitions with IP, port, and capacity

**Game mode settings:**
- Battle Royale modes (Solo, Duos, Squads)
- Creative mode
- Arena modes
- Player limits and team sizes

**Matchmaking settings:**
- Load balancing strategy
- Queue timeouts and ping limits
- Bot fill configuration
- Session assignment delays

See the complete `gameserver_lists.json` example in your installation directory.

## 🚀 First Startup

### 1. Download Neodyme
```bash
git clone https://github.com/your-repo/neodyme.git
cd neodyme
```

### 2. Install dependencies
```bash
npm install
```

### 3. Configure the server
Edit `server.properties` with your settings. **Critical security changes:**
```properties
jwtSecret=generate-a-very-long-random-string-here
gameServerSecret=another-unique-random-string-here
```

### 4. Configure content files
Create or edit configuration files in the `config/` folder:
- `xp_config.json` - XP and leveling system
- `shop_config.json` - Shop rotation settings
- `gameserver_lists.json` - Game server definitions

### 5. Start the server
```bash
# Windows:
start.bat

# Linux/Mac:
node server.js
```

## 🔍 Common Troubleshooting

### ❌ Server won't start
- Verify Node.js version 16+ is installed: `node --version`
- Check if port 3551 is available (not used by another application)
- Examine error messages in console or `logs/` directory
- Ensure all dependencies installed correctly: `npm install`

### ❌ Database errors
- **JSON/SQLite**: Verify write permissions in `data/` directory
- **MongoDB**: Ensure MongoDB service is running and accessible
- **MySQL/PostgreSQL**: Check database connection credentials and network access

### ❌ Client connection issues
- Verify server is accessible on the configured port
- Check firewall settings aren't blocking incoming connections
- Ensure `customVersion=true` if using non-standard client versions

### ❌ Shop not rotating
- Verify `autoShopRotation=true` in `server.properties`
- Check `shop_config.json` exists with valid configuration
- Ensure shop rotation time is correctly formatted ("HH:MM")
- Check server logs for shop rotation errors

### ❌ XP not being awarded
- Verify `xp_config.json` exists and contains valid XP rewards
- Check that game server is properly connected and authenticated
- Review server logs for XP calculation errors
- Ensure profile data is being saved correctly

## 🆘 Need Help?

- 📖 **Documentation**: Browse the complete wiki for detailed guides
- 🐛 **Bug Reports**: Create issues on GitHub with detailed descriptions
- 🔧 **Contributions**: Submit pull requests with improvements and fixes

**Your Neodyme server is now ready!**

Explore the web interface at `http://localhost:3551` to manage your server through the browser-based admin panel.