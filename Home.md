<div align="center">

# 🧠 Synaptik Wiki

[![Java](https://img.shields.io/badge/Java-21+-orange.svg)](https://openjdk.java.net/)
[![Quarkus](https://img.shields.io/badge/Quarkus-3.6+-blue.svg)](https://quarkus.io/)
[![React](https://img.shields.io/badge/React-18+-61DAFB.svg)](https://reactjs.org/)
[![Docker](https://img.shields.io/docker/pulls/roudranil/synaptik?logo=docker&color=2496ED)](https://hub.docker.com/r/roudranil/synaptik)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

*Where Ideas Connect - Complete Documentation Hub*

</div>

---

## 🎯 What is Synaptik?

**Synaptik** is where ideas connect—a next-generation task management application that combines TaskWarrior's powerful DNA with modern web technologies and AI integration. Built for productivity enthusiasts who need more than simple to-do lists, Synaptik offers natural language task capture, intelligent analytics, and seamless integration with AI assistants like Claude.

**Key Features:**
- 🧠 **TaskWarrior DNA**: Natural language task capture and powerful task management  
- ⚡ **Modern Stack**: Java 21 + Quarkus + React 18 for blazing-fast performance
- 🤖 **AI-First**: Native Claude integration via Model Context Protocol (MCP)
- 📊 **Smart Analytics**: Productivity insights and intelligent dashboards
- 🐳 **Container-Ready**: Multi-architecture Docker images with semantic versioning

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

## 🚀 Quick Start

Get Synaptik running in under 2 minutes with Docker:

### Prerequisites
- **Docker Desktop** - [Download here](https://www.docker.com/products/docker-desktop/)

### Installation Options

**Option 1: One-Click Install (Recommended)**
```bash
curl -sSL https://raw.githubusercontent.com/Dukeroyahl/synaptik/main/install.sh | bash
```

**Option 2: Docker Compose (Production-Ready)**
```bash
# Create dedicated folder, download configuration files and start
mkdir synaptik && cd synaptik && \
curl -sSL https://raw.githubusercontent.com/Dukeroyahl/synaptik/main/dist/docker-compose.yml -o docker-compose.yml && \
curl -sSL https://raw.githubusercontent.com/Dukeroyahl/synaptik/main/.env.example -o .env && \
docker-compose up -d
```

### 🌐 Access Your Application
- **Web App**: http://localhost:3000
- **API**: http://localhost:8080  
- **API Documentation**: http://localhost:8080/q/swagger-ui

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
git clone https://github.com/Dukeroyahl/synaptik.git
cd synaptik
./scripts/synaptik.sh setup

# Start development environment  
./scripts/synaptik.sh dev
```

See the complete [Developer Guide](Developer-Guide) for detailed development instructions.

---

## 📱 Project Status

**Current Version**: 1.0.0  
**Status**: Active Development  
**License**: MIT  

### Recent Updates
- ✅ Complete Java/Quarkus backend migration
- ✅ Enterprise-grade architecture
- ✅ Docker containerization with semantic versioning
- ✅ MCP server for AI integration
- ✅ Comprehensive documentation

See [Changelog](Changelog) for detailed release notes.

---

## 🤝 Community & Support

- **Issues**: [GitHub Issues](https://github.com/Dukeroyahl/Synaptik/issues)
- **Discussions**: [GitHub Discussions](https://github.com/Dukeroyahl/Synaptik/discussions)  
- **Contributing**: See [Contributing Guide](Contributing)
- **License**: [MIT License](https://github.com/Dukeroyahl/Synaptik/blob/main/LICENSE)
      }
    }
  }
}
```

3. **Restart Claude Desktop** to load the MCP server

### Available MCP Tools
- **Task Management**: Create, update, complete, and delete tasks
- **Smart Queries**: Get tasks by status, project, tags, or priority
- **Data Import**: Import tasks from external sources
- **Analytics**: Retrieve productivity insights and statistics

---

## 📖 Documentation

### 👥 For Users
- **[User Guide](docs/WIKI.md#user-guide)** - Complete user documentation
- **[Quick Start Tutorial](docs/WIKI.md#quick-start)** - Get started in minutes
- **[MCP Integration Guide](mcp-server/README.md)** - AI assistant setup

### 💻 For Developers  
- **[Developer Guide](docs/WIKI.md#developer-guide)** - Technical documentation
- **[Contributing Guidelines](CONTRIBUTING.md)** - How to contribute
- **[Development Setup](DEVELOPMENT.md)** - Local development environment

