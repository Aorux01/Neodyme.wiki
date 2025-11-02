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

The server is primarily configured via the `server.properties` file. Here are the essential settings:

### 🔧 Basic Settings
```properties
# Port the server listens on
port=3551

# Versions
version=1.0.1
apiVersion=v1.1

# Client version compatibility
customVersion=true
fnVersion=3.60
```

### 🗄️ Database Configuration
Neodyme supports multiple database types:

```properties
# Available options: json, sqlite, mongodb, mysql, postgresql
databaseType=json
databasePath=data/

# For SQLite:
# databaseType=sqlite
# databasePath=data/neodyme.db

# For MongoDB:
# databaseType=mongodb
# databasePath=mongodb://localhost:27017/neodyme
```

**Recommendations:**
- 🟢 **JSON**: Perfect for development and small servers
- 🟡 **SQLite**: Good performance/ease balance
- 🔵 **MongoDB/MySQL**: Production with high data volume

### 🔐 Security & Authentication
```properties
# JWT secret key (CHANGE IN PRODUCTION!)
jwtSecret=your-super-secret-key-change-this-in-production

# Token expiration
accessTokenExpiryHours=8
refreshTokenExpiryDays=30

# Rate limiting
rateLimiting=true
maxRequestsPerMinute=100
```

### 🎮 Game Features
```properties
# Automatic shop rotation
autoShopRotation=true

# XMPP server (in-game chat)
xmppEnable=true
xmppPort=80

# Web administration interface
webInterface=true
```

### 🐞 Debug Mode
```properties
debug=true
debugRequests=false
debugResponse=false
loggingFile=true
```

## 📁 Content Configuration (config/ folder)

### 🛍️ Automatic Shop (`shop.json`)
Configure items available in the daily shop:
```json
{
  "daily": [...],
  "featured": [...]
}
```

### 📰 News System
- `BattlePassNews.json`: Battle Pass news
- `CreativeNews.json`: Creative mode news
- `SaveTheWorldNews.json`: Save the World news

### 💬 Custom Messages
- `MOTD`: Message of the Day
- `LoginMessage`: Login message
- `Emergency`: Emergency messages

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
Edit `server.properties` with your settings:
```properties
# Change at least these security values:
jwtSecret=my-very-long-and-complex-secret-key
gameServerSecret=another-secret-key-for-game-servers
```

### 4. Start the server
```bash
# Windows:
start.bat

# Linux/Mac:
node server.js
```

### 5. Verify operation
Open your browser and go to:
```
http://localhost:3551/status
```

You should see server information.

## 🔍 Common Troubleshooting

### ❌ Server won't start
- Verify Node.js is installed
- Check port 3551 is not in use
- Check logs in the `logs/` folder

### ❌ Client can't connect
- Verify DNS/hosts configuration
- Ensure `customVersion=true`
- Check firewall rules

### ❌ Database errors
- For JSON/SQLite: check `data/` folder permissions
- For MongoDB/MySQL: verify service is running

## 📖 Next Steps

- 📚 [System Architecture](architecture.md) - Understand internal workings
- 🔐 [Security](security.md) - Configure authentication and certificates
- 🎮 [Matchmaking](matchmaking.md) - Configure matchmaking system
- 🚀 [Deployment](deployment.md) - Deploy to production

## 🆘 Need Help?

- 📖 Check the full documentation
- 🐛 Report bugs on GitHub
- 💬 Join our Discord for support

**Your server is now operational!** 🎉