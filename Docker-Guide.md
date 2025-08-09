# 🐳 Docker Guide

Comprehensive guide for using Docker with Synaptik, from development to production deployment.

## 📖 Table of Contents

- [Overview](#overview)
- [Available Images](#available-images)
- [Quick Start](#quick-start)
- [Development Setup](#development-setup)
- [Production Deployment](#production-deployment)
- [Configuration](#configuration)
- [Troubleshooting](#troubleshooting)

---

## Overview

Synaptik is designed as a containerized application with separate services for frontend, backend, database, and AI integration. All components can be deployed using Docker and Docker Compose.

### Architecture
```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Frontend      │    │     Backend      │    │    MongoDB      │
│   (nginx)       │    │   (Quarkus)      │    │   (Database)    │
│   Port: 3000    │    │   Port: 8080     │    │  Port: 27017    │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │
                     ┌──────────▼─────────┐
                     │   MCP Server       │
                     │   (Node.js)        │
                     │   stdio/bridge     │
                     └────────────────────┘
```

---

## Available Images

Synaptik publishes multi-architecture Docker images to Docker Hub under the `roudranil/synaptik` repository.

### Component Images

| Image | Description | Architecture |
|-------|-------------|--------------|
| `roudranil/synaptik:frontend-latest` | React frontend with nginx | `linux/amd64`, `linux/arm64` |
| `roudranil/synaptik:backend-latest` | Quarkus API server | `linux/amd64`, `linux/arm64` |
| `roudranil/synaptik:mcp-server-latest` | MCP integration server | `linux/amd64`, `linux/arm64` |

### Tag Strategy

**Latest Tags (Rolling):**
- `frontend-latest` - Always points to newest stable frontend
- `backend-latest` - Always points to newest stable backend  
- `mcp-server-latest` - Always points to newest stable MCP server

**Version Tags (Pinned):**
- `frontend-1.0.0` - Specific frontend version
- `backend-1.0.0` - Specific backend version
- `mcp-server-1.0.0` - Specific MCP server version

**Version Series Tags:**
- `frontend-1.0` - Latest patch of 1.0.x series
- `frontend-1` - Latest minor of 1.x.x series

### Production Recommendations

**✅ Recommended for Production:**
```dockerfile
# Pin to exact versions
FROM roudranil/synaptik:backend-1.0.0
FROM roudranil/synaptik:frontend-1.0.0
```

**❌ Not Recommended for Production:**
```dockerfile
# Avoid latest tags in production
FROM roudranil/synaptik:backend-latest
```

---

## Quick Start

### One-Click Install

The fastest way to get Synaptik running:

```bash
curl -sSL https://raw.githubusercontent.com/Dukeroyahl/synaptik/main/install.sh | bash
```

This script will:
1. Download the Docker Compose configuration
2. Pull all required images
3. Start all services with default settings
4. Display access URLs

### Manual Docker Compose

For more control over the installation:

```bash
# Create project directory
mkdir synaptik && cd synaptik

# Download configuration files
curl -sSL https://raw.githubusercontent.com/Dukeroyahl/synaptik/main/dist/docker-compose.yml -o docker-compose.yml
curl -sSL https://raw.githubusercontent.com/Dukeroyahl/synaptik/main/.env.example -o .env

# Customize environment variables (optional)
nano .env

# Start services
docker-compose up -d

# View logs
docker-compose logs -f
```

### Individual Containers

Run components separately:

```bash
# Start MongoDB
docker run -d --name synaptik-mongo \
  -p 27017:27017 \
  -v synaptik-data:/data/db \
  mongo:6-jammy

# Start Backend
docker run -d --name synaptik-backend \
  -p 8080:8080 \
  -e QUARKUS_MONGODB_CONNECTION_STRING=mongodb://host.docker.internal:27017 \
  -e QUARKUS_MONGODB_DATABASE=synaptik \
  roudranil/synaptik:backend-latest

# Start Frontend
docker run -d --name synaptik-frontend \
  -p 3000:80 \
  -e VITE_API_URL=http://localhost:8080 \
  roudranil/synaptik:frontend-latest
```

---

## Development Setup

### Development Docker Compose

For development with live reloading:

```yaml
# docker-compose.dev.yml
version: '3.8'
services:
  mongodb:
    image: mongo:6-jammy
    container_name: synaptik-mongo-dev
    ports:
      - "27017:27017"
    volumes:
      - synaptik-dev-data:/data/db
    environment:
      MONGO_INITDB_DATABASE: synaptik

  # Development: Run backend and frontend locally
  # Backend: cd server && ./gradlew quarkusDev
  # Frontend: cd client && npm run dev

volumes:
  synaptik-dev-data:
```

### Development Workflow

```bash
# Clone repository
git clone https://github.com/Dukeroyahl/synaptik.git
cd synaptik

# Start database only
docker-compose -f docker-compose.dev.yml up -d mongodb

# Install dependencies
npm run install:all

# Start development servers
npm run dev  # Runs both frontend and backend in dev mode
```

### Building Development Images

```bash
# Build all images locally
./scripts/build-docker.sh

# Build individual images
cd client && docker build -t synaptik-frontend-dev .
cd server && docker build -t synaptik-backend-dev .
cd mcp-server && docker build -t synaptik-mcp-dev .
```

---

## Production Deployment

### Production Docker Compose

```yaml
# docker-compose.prod.yml
version: '3.8'
services:
  mongodb:
    image: mongo:6-jammy
    container_name: synaptik-mongo
    restart: unless-stopped
    ports:
      - "27017:27017"
    volumes:
      - synaptik-data:/data/db
      - ./mongo-init:/docker-entrypoint-initdb.d
    environment:
      MONGO_INITDB_DATABASE: synaptik
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: ${MONGO_ROOT_PASSWORD}
    networks:
      - synaptik-network

  backend:
    image: roudranil/synaptik:backend-1.0.0  # Pin version
    container_name: synaptik-backend
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      QUARKUS_MONGODB_CONNECTION_STRING: mongodb://mongodb:27017
      QUARKUS_MONGODB_DATABASE: synaptik
      QUARKUS_HTTP_CORS_ORIGINS: ${FRONTEND_URL}
    depends_on:
      - mongodb
    networks:
      - synaptik-network
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  frontend:
    image: roudranil/synaptik:frontend-1.0.0  # Pin version
    container_name: synaptik-frontend
    restart: unless-stopped
    ports:
      - "3000:80"
    environment:
      VITE_API_URL: ${API_URL}
    depends_on:
      - backend
    networks:
      - synaptik-network

volumes:
  synaptik-data:

networks:
  synaptik-network:
    driver: bridge
```

### Production Environment Variables

```bash
# .env.prod
MONGO_ROOT_PASSWORD=your_secure_password
FRONTEND_URL=http://localhost:3000
API_URL=http://localhost:8080
ENVIRONMENT=production
```

### SSL/TLS with Reverse Proxy

Using nginx as reverse proxy with SSL:

```yaml
# docker-compose.ssl.yml
version: '3.8'
services:
  nginx:
    image: nginx:alpine
    container_name: synaptik-nginx
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
      - ./ssl:/etc/nginx/ssl
    depends_on:
      - frontend
      - backend
    networks:
      - synaptik-network

  # ... other services (remove port mappings)
```

**nginx.conf:**
```nginx
events {
    worker_connections 1024;
}

http {
    upstream backend {
        server backend:8080;
    }

    upstream frontend {
        server frontend:80;
    }

    server {
        listen 80;
        server_name your-domain.com;
        return 301 https://$server_name$request_uri;
    }

    server {
        listen 443 ssl;
        server_name your-domain.com;

        ssl_certificate /etc/nginx/ssl/cert.pem;
        ssl_certificate_key /etc/nginx/ssl/key.pem;

        location /api/ {
            proxy_pass http://backend;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }

        location / {
            proxy_pass http://frontend;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }
    }
}
```

---

## Configuration

### Environment Variables

**Backend Configuration:**
```bash
# Database
QUARKUS_MONGODB_CONNECTION_STRING=mongodb://localhost:27017
QUARKUS_MONGODB_DATABASE=synaptik

# Server
QUARKUS_HTTP_PORT=8060
QUARKUS_HTTP_CORS=true
QUARKUS_HTTP_CORS_ORIGINS=http://localhost:3000

# Logging
QUARKUS_LOG_LEVEL=INFO
QUARKUS_LOG_CATEGORY_ORG_DUKEROYAHL_SYNAPTIK_LEVEL=DEBUG
```

**Frontend Configuration:**
```bash
# API
VITE_API_URL=http://localhost:8080

# Environment
VITE_ENVIRONMENT=production
VITE_LOG_LEVEL=error
```

**MCP Server Configuration:**
```bash
# Synaptik Backend
SYNAPTIK_URL=http://localhost:8080
SYNAPTIK_TIMEOUT=30000

# Logging
LOG_LEVEL=info
```

### Volume Mounts

**Data Persistence:**
```yaml
services:
  mongodb:
    volumes:
      - synaptik-data:/data/db              # Database files
      - ./backups:/backups                  # Backup location
      - ./mongo-init:/docker-entrypoint-initdb.d  # Init scripts

  backend:
    volumes:
      - ./logs:/app/logs                    # Application logs
      - ./config:/app/config                # Config overrides

  frontend:
    volumes:
      - ./nginx-logs:/var/log/nginx         # Nginx logs
```

### Resource Limits

```yaml
services:
  backend:
    deploy:
      resources:
        limits:
          cpus: '2.0'
          memory: 2G
        reservations:
          cpus: '1.0'
          memory: 1G

  frontend:
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
        reservations:
          cpus: '0.25'
          memory: 256M

  mongodb:
    deploy:
      resources:
        limits:
          cpus: '2.0'
          memory: 4G
        reservations:
          cpus: '1.0'
          memory: 2G
```

---

## Monitoring and Logging

### Health Checks

```yaml
services:
  backend:
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s

  frontend:
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:80"]
      interval: 30s
      timeout: 10s
      retries: 3

  mongodb:
    healthcheck:
      test: ["CMD", "mongosh", "--eval", "db.adminCommand('ping')"]
      interval: 30s
      timeout: 10s
      retries: 3
```

### Logging Configuration

```yaml
services:
  backend:
    logging:
      driver: "json-file"
      options:
        max-size: "100m"
        max-file: "5"
    environment:
      QUARKUS_LOG_CONSOLE_JSON: "true"

  frontend:
    logging:
      driver: "json-file"
      options:
        max-size: "50m"
        max-file: "3"
```

### Monitoring with Portainer

```yaml
# Add to docker-compose.yml
services:
  portainer:
    image: portainer/portainer-ce:latest
    container_name: synaptik-portainer
    restart: unless-stopped
    ports:
      - "9000:9000"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer_data:/data
    networks:
      - synaptik-network

volumes:
  portainer_data:
```

---

## Backup and Recovery

### Database Backup

```bash
# Create backup script
#!/bin/bash
BACKUP_DIR="./backups"
DATE=$(date +%Y%m%d_%H%M%S)

# Create backup
docker exec synaptik-mongo mongodump \
  --db synaptik \
  --out /backups/synaptik_$DATE

# Copy from container
docker cp synaptik-mongo:/backups/synaptik_$DATE $BACKUP_DIR/

# Compress
cd $BACKUP_DIR && tar -czf synaptik_$DATE.tar.gz synaptik_$DATE/
rm -rf synaptik_$DATE/
```

### Database Restore

```bash
# Restore from backup
BACKUP_FILE="synaptik_20241225_120000.tar.gz"

# Extract
tar -xzf $BACKUP_FILE

# Copy to container
docker cp synaptik_20241225_120000/ synaptik-mongo:/backups/

# Restore
docker exec synaptik-mongo mongorestore \
  --db synaptik \
  --drop \
  /backups/synaptik_20241225_120000/synaptik/
```

### Full System Backup

```bash
# Backup script for entire Synaptik setup
#!/bin/bash
BACKUP_DIR="./system-backups"
DATE=$(date +%Y%m%d_%H%M%S)

mkdir -p $BACKUP_DIR/$DATE

# Stop services
docker-compose down

# Backup volumes
docker run --rm -v synaptik_synaptik-data:/data \
  -v $PWD/$BACKUP_DIR/$DATE:/backup \
  alpine tar czf /backup/mongodb-data.tar.gz -C /data .

# Backup configuration
cp docker-compose.yml $BACKUP_DIR/$DATE/
cp .env $BACKUP_DIR/$DATE/

# Restart services
docker-compose up -d

echo "Backup completed: $BACKUP_DIR/$DATE"
```

---

## Troubleshooting

### Common Issues

**1. Port conflicts**
```bash
# Check what's using ports
lsof -i :3000  # Frontend
lsof -i :8080  # Backend
lsof -i :27017 # MongoDB

# Change ports in docker-compose.yml
ports:
  - "3001:80"  # Use different host port
```

**2. MongoDB connection issues**
```bash
# Check MongoDB logs
docker-compose logs mongodb

# Test connection
docker exec synaptik-mongo mongosh --eval "db.adminCommand('ping')"

# Check network connectivity
docker exec synaptik-backend curl -v mongodb:27017
```

**3. Frontend API connection issues**
```bash
# Check backend health
curl http://localhost:8080/health

# Verify CORS settings
curl -H "Origin: http://localhost:3000" \
     -H "Access-Control-Request-Method: GET" \
     -H "Access-Control-Request-Headers: X-Requested-With" \
     -X OPTIONS \
     http://localhost:8080/api/tasks
```

**4. Out of memory errors**
```bash
# Check container resource usage
docker stats

# Increase Docker Desktop memory allocation
# Docker Desktop → Settings → Resources → Memory (recommended: 4GB+)

# Add resource limits to docker-compose.yml
deploy:
  resources:
    limits:
      memory: 2G
```

### Debug Commands

**Container inspection:**
```bash
# View container details
docker inspect synaptik-backend

# Execute commands in container
docker exec -it synaptik-backend bash

# View container logs
docker logs -f synaptik-backend

# Check container health
docker inspect --format='{{.State.Health.Status}}' synaptik-backend
```

**Network debugging:**
```bash
# List Docker networks
docker network ls

# Inspect network
docker network inspect synaptik_default

# Test network connectivity
docker exec synaptik-backend ping mongodb
docker exec synaptik-frontend curl backend:8080/health
```

**Volume debugging:**
```bash
# List volumes
docker volume ls

# Inspect volume
docker volume inspect synaptik_synaptik-data

# Check volume contents
docker run --rm -v synaptik_synaptik-data:/data alpine ls -la /data
```

### Performance Optimization

**Image optimization:**
```dockerfile
# Multi-stage builds for smaller images
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

FROM node:18-alpine AS runtime
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
```

**Docker Compose optimization:**
```yaml
# Use specific tags instead of latest
services:
  backend:
    image: roudranil/synaptik:backend-1.0.0
    
  # Add health checks for better startup coordination
  healthcheck:
    test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
    interval: 30s
    timeout: 10s
    retries: 3
    
  # Optimize restart policies
  restart: unless-stopped
```

---

## Advanced Usage

### Multi-Environment Setup

```bash
# Development
docker-compose -f docker-compose.yml -f docker-compose.dev.yml up

# Staging
docker-compose -f docker-compose.yml -f docker-compose.staging.yml up

# Production
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up
```

### Scaling Services

```bash
# Scale backend horizontally
docker-compose up -d --scale backend=3

# Use load balancer (add nginx service)
# Configure upstream with multiple backend instances
```

### Custom Image Building

```bash
# Build with custom arguments
docker build --build-arg VERSION=1.0.0 \
             --build-arg BUILD_DATE=$(date -u +'%Y-%m-%dT%H:%M:%SZ') \
             -t synaptik-backend:custom .

# Multi-platform builds
docker buildx build --platform linux/amd64,linux/arm64 \
                    -t synaptik-backend:multi-arch .
```

---

## Related Documentation

- [Production Setup](Production-Setup) - Detailed production deployment guide
- [Configuration](Configuration) - Complete configuration reference
- [User Guide](User-Guide) - End-user documentation
- [Developer Guide](Developer-Guide) - Development setup and guidelines
