<div align="center">

# 🧠 Synaptik Wiki

[![Latest Release](https://img.shields.io/github/v/release/dukeroyahl/synaptik?logo=github&logoColor=white)](https://github.com/dukeroyahl/synaptik/releases/latest)
[![CI](https://github.com/dukeroyahl/synaptik/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/dukeroyahl/synaptik/actions/workflows/ci.yml)
[![CD](https://github.com/dukeroyahl/synaptik/actions/workflows/cd.yml/badge.svg?branch=main)](https://github.com/dukeroyahl/synaptik/actions/workflows/cd.yml)
[![Java](https://img.shields.io/badge/Java-21+-orange.svg)](https://openjdk.java.net/)
[![Quarkus](https://img.shields.io/badge/Quarkus-3.6+-blue.svg)](https://quarkus.io/)
[![React](https://img.shields.io/badge/React-18+-61DAFB.svg)](https://reactjs.org/)
[![MCP Server](https://img.shields.io/badge/MCP%20Server-stdio-orange?logo=openai&logoColor=white)](https://github.com/dukeroyahl/synaptik/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

*Your smart task management companion - Complete Documentation Hub*

</div>

---

## 🎯 What is Synaptik?

**Synaptik is your smart task management companion.** Think of it as a super-powered to-do app that actually understands what you're trying to accomplish.

**Why Synaptik is Different:**
- 🧠 **Talk naturally**: Just type "Meet with Sarah tomorrow at 3pm about the project" and it understands
- 🤖 **Works with Claude**: Ask Claude to manage your tasks - it connects directly to Synaptik
- 📊 **Shows insights**: See patterns in your productivity and get suggestions
- ⚡ **Blazing fast**: Modern technology that won't slow you down
- 🌐 **Works anywhere**: Access from any device with a web browser

**Technical Features:**
- 🧠 **TaskWarrior DNA**: Natural language task capture and powerful task management  
- ⚡ **Modern Stack**: Java 21 + Quarkus + React 18 for blazing-fast performance
- 🤖 **AI-First**: Native Claude integration via Model Context Protocol (MCP)
- 📊 **Smart Analytics**: Productivity insights and intelligent dashboards
- 🐳 **Container-Ready**: Multi-architecture Docker images with semantic versioning
- 🍎 **macOS Apple Silicon**: Primary platform with native builds

---

## 📚 Documentation Navigation

### 🚀 Getting Started
- **[Quick Start Guide](Quick-Start)** - Get running in under 2 minutes
- **[Installation Options](Installation)** - Docker, compose, and manual setup
- **[User Guide](User-Guide)** - Complete user documentation
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions

### 🤖 AI Integration  
- **[MCP Server Setup](MCP-Server)** - Claude Desktop integration
- **[AI Features](AI-Features)** - Available AI tools and capabilities
- **[API Integration](API-Integration)** - Connect with other AI assistants

### 💻 Development
- **[Developer Guide](Developer-Guide)** - Technical documentation
- **[API Documentation](API-Reference)** - Complete REST API reference  
- **[Architecture](Architecture)** - System design and technology stack
- **[Contributing](Contributing)** - How to contribute to the project

### 🐳 Deployment
- **[Docker Guide](Docker-Guide)** - Container deployment
- **[Production Setup](Production-Setup)** - Production deployment best practices
- **[Configuration](Configuration)** - Environment and settings

### 📋 Reference
- **[Changelog](Changelog)** - Release notes and version history
- **[Project Structure](Project-Structure)** - Code organization
- **[Testing Guide](Testing)** - How to test changes

---

## 🚀 Get Started in 2 Minutes

**Step 1: Install Docker** (if you don't have it)
- Download [Docker Desktop](https://www.docker.com/products/docker-desktop/) - it's free and easy to install

**Step 2: Install Synaptik**
Copy and paste this into your terminal:
```bash
curl -sSL https://raw.githubusercontent.com/dukeroyahl/synaptik/main/install.sh | bash
```

**Step 3: Start using Synaptik!**
- Open your browser and go to: **http://localhost:4000**
- Start adding tasks and see the magic happen ✨

> **That's it!** Synaptik is now running on your computer. The installer sets everything up automatically.

### 🌐 Access Your Application
- **Frontend**: http://localhost:4000
- **API**: http://localhost:9001  
- **API Documentation**: http://localhost:9001/q/swagger-ui

---

## 🤖 Quick AI Setup

Connect Synaptik with Claude Desktop in 3 simple steps:

1. **Start Synaptik** (using any option above)
2. **Add to Claude Desktop config** (see [MCP Server Setup](MCP-Server) for details)
3. **Restart Claude Desktop** and start managing tasks with AI!

---

## 🛠️ Development Setup

For developers wanting to contribute or modify Synaptik:

```bash
# Clone and setup
git clone https://github.com/dukeroyahl/synaptik.git
cd synaptik
npm run install:all

# Start development environment  
npm run dev
```

See the complete [Developer Guide](Developer-Guide) for detailed development instructions.

---

## 📱 Project Status

**Current Version**: 1.0.0  
**Status**: Active Development  
**License**: MIT  

### Recent Updates (Unreleased)
- ✅ **MCP Server badge** - Added stdio badge for Model Context Protocol integration  
- ✅ **User-friendly README** - Simplified language for non-technical users
- ✅ **Directory cleanup** - `dist/` → `docker/` for clarity and safety
- ✅ **Docker infrastructure restoration** - Recovered accidentally deleted Docker files
- ✅ **Organization update** - `Dukeroyahl` → `dukeroyahl` across all references
- ✅ **CI/CD improvements** - Fixed build issues and cleaned up workflows
- ✅ **Documentation updates** - Updated Wiki and README for better accessibility

### Latest Release (v1.0.0 - 2025-08-03)
- 🍎 **macOS Apple Silicon** native MCP binaries (Primary Platform)
- 🐧 **Linux AMD64** native MCP binaries  
- 🐳 **Docker images** with separate frontend/backend packages
- 🤖 **Claude Desktop integration** via Model Context Protocol

See [Changelog](Changelog) for detailed release notes.

---

## 🤝 Community & Support

- **Issues**: [GitHub Issues](https://github.com/dukeroyahl/synaptik/issues)
- **Discussions**: [GitHub Discussions](https://github.com/dukeroyahl/synaptik/discussions)  
- **Contributing**: See [Contributing Guide](Contributing)
- **License**: [MIT License](https://github.com/dukeroyahl/synaptik/blob/main/LICENSE)

