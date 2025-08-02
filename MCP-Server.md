# 🤖 MCP Server Setup

Complete guide for setting up Synaptik's Model Context Protocol (MCP) server to integrate with Claude Desktop and other AI assistants.

## 📖 Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Claude Desktop Setup](#claude-desktop-setup)
- [Docker Configuration](#docker-configuration)
- [Available Tools](#available-tools)
- [Troubleshooting](#troubleshooting)

---

## Overview

The Synaptik MCP server acts as a bridge between Claude and the Synaptik task management system, allowing Claude to:
- Create, update, and manage tasks
- Start and complete tasks  
- Query task status and dependencies
- Import tasks from external sources
- Retrieve productivity insights and analytics

## Prerequisites

1. **Synaptik Backend Running**: Ensure Synaptik backend is accessible at `http://localhost:8080`
2. **Docker**: Required to run the MCP server container
3. **Claude Desktop**: Latest version with MCP support

## Claude Desktop Setup

### Step 1: Start Synaptik

First, ensure Synaptik is running using any of these methods:

**Quick Start:**
```bash
curl -sSL https://raw.githubusercontent.com/Dukeroyahl/synaptik/main/install.sh | bash
```

**Docker Compose:**
```bash
mkdir synaptik && cd synaptik && \
curl -sSL https://raw.githubusercontent.com/Dukeroyahl/synaptik/main/dist/docker-compose.yml -o docker-compose.yml && \
docker-compose up -d
```

### Step 2: Configure Claude Desktop

Add the following configuration to your Claude Desktop MCP settings:

```json
{
  "mcpServers": {
    "synaptik": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "-e",
        "SYNAPTIK_URL",
        "roudranil/synaptik:mcp-server-latest"
      ],
      "env": {
        "SYNAPTIK_URL": "http://host.docker.internal:8080"
      }
    }
  }
}
```

### Step 3: Restart Claude Desktop

After adding the configuration, restart Claude Desktop to load the MCP server.

## Docker Configuration

### Available Images

The MCP server is available as Docker images:

- `roudranil/synaptik:mcp-server-latest` - Latest stable version
- `roudranil/synaptik:mcp-server-{version}` - Specific version (e.g., `mcp-server-1.0.0`)

### Manual Docker Run

You can also run the MCP server manually:

```bash
docker run -i --rm \
  -e SYNAPTIK_URL=http://host.docker.internal:8080 \
  roudranil/synaptik:mcp-server-latest
```

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `SYNAPTIK_URL` | URL to Synaptik backend API | `http://localhost:8080` |

## Available Tools

Once configured, Claude will have access to these Synaptik tools:

### Task Management
- **`create_task`** - Create new tasks with natural language
- **`update_task`** - Modify existing tasks
- **`complete_task`** - Mark tasks as completed
- **`delete_task`** - Remove tasks
- **`start_task`** - Start working on a task

### Task Queries
- **`get_tasks`** - Retrieve tasks with filtering options
- **`get_task_by_id`** - Get specific task details
- **`search_tasks`** - Search tasks by keywords
- **`get_tasks_by_status`** - Filter by status (pending, completed, etc.)
- **`get_tasks_by_project`** - Get tasks for specific projects
- **`get_tasks_by_priority`** - Filter by priority level

### Project Management
- **`create_project`** - Create new projects
- **`get_projects`** - List all projects
- **`get_project_tasks`** - Get tasks within a project

### Data Import
- **`import_tasks`** - Import tasks from external sources
- **`bulk_create_tasks`** - Create multiple tasks at once

### Analytics
- **`get_task_statistics`** - Productivity insights
- **`get_completion_trends`** - Task completion analytics

## Usage Examples

Once set up, you can interact with Synaptik through Claude:

**Create a task:**
```
"Create a task to review the quarterly reports with high priority due next Friday"
```

**Query tasks:**
```
"Show me all pending tasks for the mobile app project"
```

**Update task status:**
```
"Mark the database migration task as completed"
```

**Get analytics:**
```
"What's my task completion rate this month?"
```

## Troubleshooting

### Common Issues

**1. Claude can't connect to MCP server**
- Ensure Synaptik backend is running on port 8080
- Check Docker is installed and running
- Verify the MCP configuration syntax in Claude Desktop

**2. "Connection refused" errors**
- Confirm `SYNAPTIK_URL` points to correct backend URL
- For Windows/Linux: use `http://localhost:8080` instead of `host.docker.internal`
- Check firewall settings aren't blocking port 8080

**3. MCP server container exits immediately**
- Check Docker logs: `docker logs <container_id>`
- Ensure environment variables are set correctly
- Verify the image version exists

**4. Tools not appearing in Claude**
- Restart Claude Desktop after configuration changes
- Check MCP configuration JSON syntax
- Ensure the MCP server container is running

### Debug Commands

**Check Synaptik backend status:**
```bash
curl http://localhost:8080/health
```

**Test MCP server connectivity:**
```bash
docker run --rm \
  -e SYNAPTIK_URL=http://host.docker.internal:8080 \
  roudranil/synaptik:mcp-server-latest \
  --help
```

**View MCP server logs:**
```bash
docker logs $(docker ps --filter ancestor=roudranil/synaptik:mcp-server-latest --format "{{.ID}}")
```

### Platform-Specific Notes

**macOS:**
- Use `host.docker.internal:8080` for SYNAPTIK_URL
- Ensure Docker Desktop has sufficient resources allocated

**Windows:**
- Use `host.docker.internal:8080` for SYNAPTIK_URL
- May require running Docker as administrator

**Linux:**
- Use `localhost:8080` or `172.17.0.1:8080` for SYNAPTIK_URL
- Consider using `--network=host` flag with Docker

---

## Next Steps

- Explore [AI Features](AI-Features) for advanced usage patterns
- Check [API Integration](API-Integration) for connecting other AI assistants
- See [User Guide](User-Guide) for comprehensive task management features
