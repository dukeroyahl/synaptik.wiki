# 👥 Synaptik User Guide

Complete user documentation for getting started and using Synaptik effectively.

## 📖 Table of Contents

- [🚀 Quick Start](#-quick-start)
- [🐳 Docker Usage](#-docker-usage)  
- [🌐 Using the Web Interface](#-using-the-web-interface)
- [🤖 AI Integration](#-ai-integration)
- [📊 Features Overview](#-features-overview)
- [🚨 Troubleshooting](#-troubleshooting)

---

## 🚀 Quick Start

### Prerequisites
- **Docker Desktop** - [Download here](https://www.docker.com/products/docker-desktop/)

### Installation Options

**Option 1: One-Click Install (Recommended)**
```bash
curl -sSL https://raw.githubusercontent.com/Dukeroyahl/synaptik/main/install.sh | bash
```
This script will:
- Download the latest Docker Compose configuration
- Start all required services (frontend, backend, database)
- Set up the application with sample data

**Option 2: Manual Docker Compose**
```bash
# Create dedicated folder and download configuration
mkdir synaptik && cd synaptik
curl -sSL https://raw.githubusercontent.com/Dukeroyahl/synaptik/main/dist/docker-compose.yml -o docker-compose.yml
curl -sSL https://raw.githubusercontent.com/Dukeroyahl/synaptik/main/.env.example -o .env

# Start the application
docker-compose up -d
```

**Option 3: Development Setup**
```bash
# Clone repository for development
git clone https://github.com/Dukeroyahl/synaptik.git
cd synaptik
./scripts/synaptik.sh setup
./scripts/synaptik.sh start
```

### 🌐 Access Your Application
After installation, access Synaptik at:
- **Web Application**: http://localhost:3000
- **API Endpoint**: http://localhost:8080
- **API Documentation**: http://localhost:8080/q/swagger-ui

## 🐳 Docker Usage

### Available Images

Synaptik is distributed as containerized images for easy deployment:

#### Component Images
- **`roudranil/synaptik:frontend-latest`** - React frontend (nginx-served)
- **`roudranil/synaptik:backend-latest`** - Quarkus API server  
- **`roudranil/synaptik:mcp-server-latest`** - MCP integration server

**Note**: Use Docker Compose to orchestrate all components together.

#### Multi-Architecture Support
All images support both **linux/amd64** and **linux/arm64** platforms for broad compatibility.

### 🏷️ Available Tags

Synaptik follows semantic versioning (SemVer) for Docker images:

| Tag Pattern | Example | Description | When to Use |
|-------------|---------|-------------|-------------|
| `component-latest` | `roudranil/synaptik:frontend-latest` | Always the newest stable release | Development, testing |
| `component-X.Y.Z` | `roudranil/synaptik:frontend-1.2.3` | Exact version, never changes | Production (recommended) |
| `component-X.Y` | `roudranil/synaptik:frontend-1.2` | Latest patch of minor version | Stable with security updates |
| `component-X` | `roudranil/synaptik:frontend-1` | Latest minor of major version | Major version compatibility |

### Production Recommendations

**✅ Recommended for Production:**
```bash
# Pin to exact version
docker run -p 8080:8080 roudranil/synaptik:backend-1.0.0
```

**❌ Not Recommended for Production:**
```bash
# Avoid 'latest' tags in production
docker run -p 8080:8080 roudranil/synaptik:backend-latest
```

## 🌐 Using the Web Interface

### Dashboard Overview

The Synaptik dashboard provides a comprehensive view of your tasks and projects:

#### Main Navigation
- **📋 Dashboard**: Overview of tasks, projects, and productivity metrics
- **📅 Calendar**: Time-based view of tasks and deadlines  
- **📊 Projects**: Project management and organization
- **🎯 Eisenhower Matrix**: Priority-based task organization

#### Task Management

**Creating Tasks:**
1. Click the "Add Task" button or use the quick capture input
2. Enter task description using natural language
3. Synaptik automatically extracts:
   - Priority levels (high, medium, low)
   - Due dates ("due tomorrow", "next Friday")
   - Projects and tags
   - Dependencies

**Example task inputs:**
```
"Review quarterly reports with high priority due next Friday"
"Call client about project update - medium priority #sales"
"Fix database bug blocking deployment - urgent depends:code-review"
```

**Task Actions:**
- ✅ **Complete**: Mark task as done
- ▶️ **Start**: Begin working on a task
- ⏸️ **Pause**: Temporarily pause active tasks
- ✏️ **Edit**: Modify task details
- 🔗 **Link**: Create dependencies between tasks
- 🗑️ **Delete**: Remove tasks

#### Project Organization

**Creating Projects:**
1. Navigate to the Projects page
2. Click "New Project"
3. Set project name, description, and color
4. Assign tasks to the project

**Project Features:**
- Hierarchical project structure
- Progress tracking and completion percentage
- Mindmap visualization of project tasks
- Gantt-style timeline view

### Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl/Cmd + N` | New task |
| `Ctrl/Cmd + Enter` | Save task |
| `Escape` | Cancel/Close dialog |
| `Ctrl/Cmd + /` | Focus search |
| `Space` | Toggle task completion |

## 🤖 AI Integration

### Claude Desktop Setup

Synaptik integrates seamlessly with Claude Desktop through the Model Context Protocol (MCP):

1. **Ensure Synaptik is running**
2. **Configure Claude Desktop** with the MCP server (see [MCP Server Setup](MCP-Server))
3. **Restart Claude Desktop**
4. **Start managing tasks through natural language**

### AI-Powered Features

**Natural Language Task Creation:**
```
Claude: "I need to create a task for reviewing the marketing presentation due next week with high priority"
```

**Smart Task Queries:**
```
Claude: "Show me all overdue tasks"
Claude: "What tasks are blocking the mobile app project?"
Claude: "List my high-priority tasks for this week"
```

**Productivity Insights:**
```
Claude: "How's my task completion rate this month?"
Claude: "What projects need the most attention?"
```

## 📊 Features Overview

### Core Task Management

**TaskWarrior DNA:**
- Natural language task capture and parsing
- Flexible tagging and categorization
- Priority and urgency calculations
- Dependency management and blocking relationships

**Modern Enhancements:**
- Real-time updates and synchronization
- Rich task metadata (attachments, notes, time tracking)
- Advanced filtering and search capabilities
- Bulk operations and batch processing

### Project Management

**Hierarchical Organization:**
- Multi-level project structures
- Task inheritance and propagation
- Progress rollup and reporting
- Resource allocation tracking

**Visualization Tools:**
- Interactive mindmaps for project exploration
- Gantt charts for timeline management
- Dependency graphs for relationship mapping
- Kanban boards for workflow optimization

### Analytics and Insights

**Productivity Metrics:**
- Task completion rates and trends
- Time-to-completion analysis
- Priority distribution insights
- Project velocity tracking

**Reporting Features:**
- Customizable dashboards
- Export capabilities (CSV, JSON)
- Historical trend analysis
- Performance comparisons

### Calendar Integration

**Time-Based Views:**
- Calendar visualization of due dates
- Timeline view for project planning
- Deadline tracking and alerts
- Schedule optimization suggestions

## 🚨 Troubleshooting

### Common Issues

**1. Cannot access Synaptik at localhost:3000**
```bash
# Check if containers are running
docker ps

# View container logs
docker-compose logs frontend
docker-compose logs backend

# Restart services
docker-compose restart
```

**2. Tasks not saving/loading**
```bash
# Check database connection
docker-compose logs mongodb

# Verify backend API
curl http://localhost:8080/health

# Restart backend service
docker-compose restart backend
```

**3. Slow performance**
```bash
# Check container resource usage
docker stats

# Increase Docker Desktop memory allocation (recommended: 4GB+)
# Restart Docker Desktop
```

**4. Claude MCP integration not working**
- Verify Synaptik backend is accessible at port 8080
- Check MCP configuration syntax in Claude Desktop
- Restart Claude Desktop after configuration changes
- See detailed [MCP troubleshooting guide](MCP-Server#troubleshooting)

### Log Collection

**View application logs:**
```bash
# All services
docker-compose logs

# Specific service
docker-compose logs backend
docker-compose logs frontend
docker-compose logs mongodb

# Follow logs in real-time
docker-compose logs -f
```

**Enable debug logging:**
Edit your `.env` file:
```env
QUARKUS_LOG_LEVEL=DEBUG
VITE_LOG_LEVEL=debug
```

### Performance Optimization

**For better performance:**
1. Allocate at least 4GB RAM to Docker Desktop
2. Use SSD storage for Docker volumes
3. Close unnecessary applications
4. Consider using specific version tags instead of `:latest`

### Database Management

**Backup data:**
```bash
# Create backup
docker exec synaptik-mongodb mongodump --db synaptik --out /backup

# Copy backup from container
docker cp synaptik-mongodb:/backup ./synaptik-backup
```

**Reset database:**
```bash
# Stop services
docker-compose down

# Remove database volume
docker volume rm synaptik_mongodb-data

# Restart with fresh database
docker-compose up -d
```

---

## 🔗 Related Documentation

- [MCP Server Setup](MCP-Server) - AI integration with Claude Desktop
- [Developer Guide](Developer-Guide) - Technical documentation for developers
- [Docker Guide](Docker-Guide) - Advanced Docker deployment options
- [API Integration](API-Integration) - Integrating with external systems
