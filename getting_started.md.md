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
version=1.0.1

# API version compatibility - determines which client APIs are available
apiVersion=v1.1

# When true, allows clients with any game version to connect
# When false, forces clients to use the specific version below
customVersion=true

# Specific Fortnite game version required if customVersion is false
fnVersion=3.60
```

### 🐞 Debug Settings
```properties
# Enable general debug mode - shows basic server operations and errors
debug=true

# Log all incoming client requests to console (can be verbose)
debugRequests=false

# Log all server responses sent to clients (can be very verbose)
debugResponse=false

# Log client IP addresses in console (privacy consideration)
debugIps=false

# Save server logs to files in the logs/ directory
loggingFile=true

# Automatically delete log files older than this number of days
loggingFileExpireDays=7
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
databaseBackupExpireDays=7

# Format JSON database files for human readability (adds whitespace)
jsonBeautify=true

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
LimitBodySize=50mb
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

# Individual event toggles - set to true to activate specific events
bEnableGeodeEvent=false
bEnableCrackInTheSky=false
bEnableS4OddityPrecursor=false
bEnableS4OddityExecution=false
bEnableS5OddityPrecursor=false
bEnableS5OddityExecution=false
bEnableBlockbusterRiskyEvent=false
bEnableCubeLightning=false
bEnableCubeLake=false

# Event timing - set to future dates to schedule automatic activation
geodeEventStartDate=2024-01-01T18:00:00.000Z
S5OddityPrecursorDate=2020-12-15T18:00:00.000Z
S5OddityExecutionDate=2021-01-05T18:00:00.000Z
cubeSpawnDate=2021-06-15T18:00:00.000Z
cubeLakeDate=2021-07-01T18:00:00.000Z
```

### 👥 Server Capacity
```properties
# Maximum number of concurrent player connections
maxPlayers=10000

# Percentage of maxPlayers at which waiting room activates
# Example: 80% of 10000 = 8000 players triggers waiting room
waitingRoomThreshold=80

# Waiting time multiplier (minutes per percentage over threshold)
# Example: 81% full = 2 min wait, 82% = 4 min, etc.
waitingRoom_1=2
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

### 🛍️ Automatic Shop (`shop.json`)
```json
{
  "daily": [
    // Items that rotate daily in the item shop
  ],
  "featured": [
    // Featured items with special placement and longer durations
  ]
}
```

### 📰 News System
- `BattlePassNews.json`: Battle Pass announcements and updates
- `CreativeNews.json`: Creative mode discoveries and featured islands
- `SaveTheWorldNews.json`: Save the World mission alerts and events

### 💬 Custom Messages
- `MOTD`: Message of the Day - displayed when players first connect
- `LoginMessage`: Shown during login process
- `Emergency`: Critical announcements for server issues or important updates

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

### 4. Start the server
```bash
# Windows:
start.bat

# Linux/Mac:
node server.js
```

### 5. Verify operation
Open your browser and navigate to:
```
http://localhost:3551/status
```
You should see server status information confirming it's running correctly.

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

## 📖 Next Steps

- 📚 [System Architecture](architecture.md) - Deep dive into Neodyme's internal structure
- 🔐 [Security Guide](security.md) - Advanced security configuration and best practices
- 🎮 [Matchmaking System](matchmaking.md) - Configure and optimize player matching
- 🚀 [Production Deployment](deployment.md) - Scale your server for production usage

## 🆘 Need Help?

- 📖 **Documentation**: Browse the complete wiki for detailed guides
- 🐛 **Bug Reports**: Create issues on GitHub with detailed descriptions
- 💬 **Community Support**: Join our Discord server for real-time help
- 🔧 **Contributions**: Submit pull requests with improvements and fixes

**Your Neodyme server is now ready!** 🎉

Next, explore the web interface at `http://localhost:3551` to manage your server through the browser-based admin panel.