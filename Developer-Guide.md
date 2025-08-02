# 💻 Synaptik Developer Guide

Technical documentation for developers working on Synaptik.

## 📖 Table of Contents

- [🏗️ Architecture Overview](#-architecture-overview)
- [📁 Project Structure](#-project-structure)  
- [🚀 Development Setup](#-development-setup)
- [🔧 Development Workflow](#-development-workflow)
- [🐳 Docker Development](#-docker-development)
- [🧪 Testing](#-testing)
- [📋 API Reference](#-api-reference)

---

## 🏗️ Architecture Overview

### System Architecture
Synaptik follows a modern, reactive architecture pattern with clear separation of concerns:

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   React Client  │────│  Quarkus Backend │────│   MongoDB       │
│   (Port 5173)   │    │   (Port 8080)    │    │  (Port 27017)   │
└─────────────────┘    └──────────────────┘    └─────────────────┘
         │                        │
         └────────────────────────┼─────────────────────────────────┐
                                  │                                 │
                       ┌──────────▼─────────┐         ┌─────────────▼──┐
                       │   MCP Server       │         │  AI Assistants │
                       │   (Node.js/stdio)  │         │   (Claude)     │
                       └────────────────────┘         └────────────────┘
```

### Technology Stack Details

#### Frontend Stack
- **React 18**: Modern functional components with hooks
- **TypeScript 5+**: Type safety and enhanced developer experience
- **Vite**: Fast build tool and development server
- **Material-UI**: Google's Material Design components
- **Zustand**: Lightweight state management
- **React Router**: Client-side routing
- **Axios**: HTTP client for API communication

#### Backend Stack
- **Java 21**: Latest LTS with modern language features
- **Quarkus 3.6+**: Kubernetes-native Java framework
- **Reactive Programming**: Non-blocking I/O with Mutiny
- **JAX-RS**: RESTful web services
- **MongoDB Panache**: Reactive MongoDB integration
- **Jackson**: JSON serialization/deserialization
- **Bean Validation**: Input validation and constraints

#### Infrastructure
- **MongoDB**: Document database for flexible data storage
- **Docker**: Containerization for all services
- **Docker Compose**: Multi-service orchestration
- **Node.js**: MCP server runtime

## 📁 Project Structure

```
synaptik/
├── 📋 README.md                 # Project overview and quick start
├── 📦 package.json              # Root package configuration
├── 🐳 docker-compose.yml        # Multi-service Docker setup
├── 📜 install.sh                # One-click installation script
├── 📄 LICENSE                   # MIT license
├── 📋 CHANGELOG.md              # Version history and release notes
├── 🤝 CONTRIBUTING.md           # Contribution guidelines
│
├── 🖥️ client/                   # React Frontend Application
│   ├── 📦 package.json          # Frontend dependencies
│   ├── ⚙️ vite.config.ts        # Vite build configuration
│   ├── 📝 tsconfig.json         # TypeScript configuration
│   ├── 🐳 Dockerfile            # Frontend container
│   ├── 🌐 nginx.conf            # Production nginx config
│   ├── 📄 index.html            # Main HTML template
│   └── 📁 src/                  # Source code
│       ├── 🎯 main.tsx          # Application entry point
│       ├── 📱 App.tsx           # Root component
│       ├── ⚙️ config.ts         # Configuration settings
│       ├── 🎨 index.css         # Global styles
│       ├── 🧩 components/       # Reusable UI components
│       ├── 🪝 hooks/            # Custom React hooks
│       ├── 📄 pages/            # Page-level components
│       ├── 🔧 services/         # API and business logic
│       ├── 💾 stores/           # State management (Zustand)
│       ├── 📊 types/            # TypeScript type definitions
│       └── 🛠️ utils/            # Utility functions
│
├── 🖥️ server/                   # Java/Quarkus Backend
│   ├── 🐳 Dockerfile            # Backend container
│   ├── ⚙️ build.gradle          # Gradle build configuration
│   ├── 📋 settings.gradle       # Gradle settings
│   ├── 🔧 gradle.properties     # Gradle properties
│   ├── 🏃 gradlew               # Gradle wrapper (Unix)
│   ├── 🏃 gradlew.bat           # Gradle wrapper (Windows)
│   └── 📁 src/
│       ├── 📁 main/
│       │   ├── ☕ java/          # Java source code
│       │   │   └── 📦 org/dukeroyahl/synaptik/
│       │   │       ├── 🌐 controller/    # REST controllers
│       │   │       ├── 🏢 service/       # Business logic services
│       │   │       ├── 📊 model/         # Data models and entities
│       │   │       ├── 💾 repository/    # Data access layer
│       │   │       ├── 📝 dto/           # Data Transfer Objects
│       │   │       ├── 🛡️ exception/     # Custom exceptions
│       │   │       ├── ⚙️ config/        # Configuration classes
│       │   │       └── 🛠️ util/          # Utility classes
│       │   └── 📁 resources/
│       │       └── ⚙️ application.properties  # Application config
│       └── 📁 test/             # Test code (mirrors main structure)
│
├── 🤖 mcp-server/               # Model Context Protocol Server
│   ├── 📦 package.json          # MCP server dependencies
│   ├── 🐳 Dockerfile            # MCP server container
│   ├── 🌉 mcp-bridge.js         # Main MCP bridge implementation
│   └── 📋 README.md             # MCP server documentation
│
├── 📚 docs/                     # Documentation
│   ├── 👥 USER-GUIDE.md         # Complete user documentation
│   ├── 💻 DEVELOPER-GUIDE.md    # Technical documentation
│   └── 📋 CHANGELOG.md          # Detailed version history
│
└── 🔧 scripts/                  # Management Scripts
    ├── 📜 synaptik.sh           # Main management script
    ├── 🐳 build-docker.sh       # Docker image building
    ├── 🐳 build-mcp-image.sh    # MCP image building
    └── 🚀 push-docker.sh        # Image publishing
```

## 🚀 Development Setup

### Prerequisites
- **Java 21+** - [Download OpenJDK](https://openjdk.java.net/)
- **Node.js 18+** - [Download Node.js](https://nodejs.org/)
- **Docker** - [Download Docker Desktop](https://www.docker.com/products/docker-desktop/)
- **Git** - [Download Git](https://git-scm.com/)

### Quick Setup

```bash
# Clone the repository
git clone https://github.com/Dukeroyahl/synaptik.git
cd synaptik

# Run initial setup (installs dependencies, sets up database)
./scripts/synaptik.sh setup

# Start development environment
./scripts/synaptik.sh dev
```

The setup script will:
1. Install all frontend and backend dependencies
2. Start MongoDB (via Docker or local installation)
3. Set up development database with sample data
4. Configure environment variables

### Manual Setup

If you prefer manual setup:

```bash
# Install root dependencies
npm install

# Install frontend dependencies
cd client && npm install && cd ..

# Install MCP server dependencies  
cd mcp-server && npm install && cd ..

# Start MongoDB
docker run -d --name synaptik-mongo \
  -p 27017:27017 \
  -v synaptik-data:/data/db \
  mongo:6-jammy

# Start backend (in one terminal)
cd server && ./gradlew quarkusDev

# Start frontend (in another terminal)  
cd client && npm run dev
```

## 🔧 Development Workflow

### Development Servers

**Start all services:**
```bash
npm run dev
```

**Individual services:**
```bash
# Backend only (Quarkus dev mode with hot reload)
npm run server:dev

# Frontend only (Vite dev server)
npm run client:dev

# MCP server (for AI integration testing)
cd mcp-server && npm start
```

### Development URLs
- **Frontend**: http://localhost:5173 (Vite dev server)
- **Backend API**: http://localhost:8080
- **API Documentation**: http://localhost:8080/q/swagger-ui
- **Dev UI**: http://localhost:8080/q/dev-ui (Quarkus dev tools)

### Hot Reload

Both frontend and backend support hot reload during development:

- **Frontend**: Vite automatically reloads on file changes
- **Backend**: Quarkus dev mode recompiles and reloads on Java file changes
- **Database**: Changes are persisted between restarts

## 🐳 Docker Development

### Full Stack with Docker Compose

```bash
# Build and start all services
npm run docker:full

# View logs
npm run docker:full:logs

# Stop services
npm run docker:full:down
```

### Individual Docker Services

```bash
# Build frontend image
cd client && docker build -t synaptik-frontend .

# Build backend image  
cd server && docker build -t synaptik-backend .

# Build MCP server image
cd mcp-server && docker build -t synaptik-mcp .
```

## 🧪 Testing

### Backend Testing

```bash
cd server

# Run all tests
./gradlew test

# Run with coverage
./gradlew test jacocoTestReport

# Run specific test class
./gradlew test --tests "*TaskServiceTest*"

# Continuous testing
./gradlew test --continuous
```

### Frontend Testing

```bash
cd client

# Run unit tests
npm test

# Run with coverage
npm run test:coverage

# Run in watch mode
npm run test:watch

# Run e2e tests (if configured)
npm run test:e2e
```

### Integration Testing

```bash
# Start test environment
./scripts/synaptik.sh test

# Run integration tests
cd server && ./gradlew integrationTest
```

## 📋 API Reference

### Authentication
Currently, Synaptik operates without authentication for development. Production deployment should implement proper authentication.

### Core Endpoints

**Tasks:**
- `GET /api/tasks` - List all tasks
- `POST /api/tasks` - Create new task
- `GET /api/tasks/{id}` - Get task by ID
- `PUT /api/tasks/{id}` - Update task
- `DELETE /api/tasks/{id}` - Delete task
- `PATCH /api/tasks/{id}/complete` - Mark task as complete
- `PATCH /api/tasks/{id}/start` - Start task

**Projects:**
- `GET /api/projects` - List all projects
- `POST /api/projects` - Create new project
- `GET /api/projects/{id}` - Get project by ID
- `PUT /api/projects/{id}` - Update project
- `DELETE /api/projects/{id}` - Delete project

**Analytics:**
- `GET /api/analytics/overview` - Get overview statistics
- `GET /api/analytics/completion-trends` - Get completion trends
- `GET /api/analytics/productivity` - Get productivity metrics

### Interactive API Documentation

Access the full API documentation at: http://localhost:8080/q/swagger-ui

## 🔧 Build and Deployment

### Production Build

```bash
# Build frontend for production
cd client && npm run build

# Build backend uber-jar
cd server && ./gradlew build

# Build all Docker images
./scripts/build-docker.sh
```

### Environment Configuration

**Backend** (`server/src/main/resources/application.properties`):
```properties
# Database
quarkus.mongodb.connection-string=mongodb://localhost:27017
quarkus.mongodb.database=synaptik

# Server
quarkus.http.port=8080
quarkus.http.cors=true

# Logging
quarkus.log.level=INFO
```

**Frontend** (`client/src/config.ts`):
```typescript
export const config = {
  apiUrl: import.meta.env.VITE_API_URL || 'http://localhost:8080',
  environment: import.meta.env.VITE_ENVIRONMENT || 'development'
}
```

---

## 🔗 Related Documentation

- [User Guide](User-Guide) - Complete user documentation
- [API Integration](API-Integration) - Integrating with external systems
- [Contributing](Contributing) - How to contribute to the project
- [Docker Guide](Docker-Guide) - Container deployment guide
