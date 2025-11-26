# Production Deployment

The Amina project is deployed to production using a containerized architecture managed by Docker Compose. This approach ensures consistency and isolation for the bot and its dependent services. The deployment process is automated through shell scripts that prepare a remote or local server by setting up the required configuration files and directory structure.

The production environment consists of three core services: the **amina** Discord bot itself, a **lavalink** server for audio playback, and an **uptime-kuma** instance for service monitoring. These services communicate over a dedicated Docker bridge network. Deployment can be initiated to a remote VPS via SSH or executed directly on a local server.

**Sources:** docker-compose.prod.yml, scripts/vps.sh, docker-compose.yml, scripts/local.sh, lavalink/application.yml, app.json, package.json

## Architecture Overview

The production architecture is defined in `docker-compose.prod.yml`. It orchestrates three separate services that run in their own containers but are connected via a shared network.

**Sources:** docker-compose.prod.yml:5-71

### Services

| Service | Image | Description |
|---------|-------|-------------|
| **amina** | `vikshan/amina:latest` | The main Discord bot application |
| **lavalink** | `ghcr.io/lavalink-devs/lavalink:latest` | Audio server for music functionality |
| **uptime-kuma** | `louislam/uptime-kuma:nightly2` | Monitoring tool for bot and Lavalink health |

### Network Architecture

The services run within a Docker bridge network called `amina-network`, allowing inter-service communication using container names as hostnames. This ensures isolation while maintaining connectivity:

- **Amina** connects to Lavalink via `http://lavalink:2333`
- **Uptime-kuma** monitors both services via HTTP health checks
- All services persist data through named volumes

### Volume Management

Persistent data is stored in Docker named volumes:

- `amina_data` - Bot database and cache
- `lavalink_data` - Audio cache and tracks
- `uptime_data` - Monitoring history and configuration

## Deployment Scripts

The repository provides shell scripts to automate the setup of the production environment on a server. These scripts handle prerequisite checks, cloning the repository, and arranging configuration files.

### Remote VPS Deployment (`vps.sh`)

The `scripts/vps.sh` script is designed to deploy the application to a remote server over SSH. It takes an SSH connection string (`user@host`) and an optional deployment path as arguments.

**Sources:** scripts/vps.sh

**Usage:**
```bash
./scripts/vps.sh user@your-vps-ip [/path/to/deploy]
```

**Process:**
1. Validates SSH connectivity
2. Clones the repository on the remote server
3. Creates necessary configuration directories
4. Prompts for required environment variables
5. Generates `.env` and `secrets.json`
6. Starts Docker containers
7. Verifies service health

### Local Deployment (`local.sh`)

The `scripts/local.sh` script deploys the application to your local machine for development or testing purposes.

**Sources:** scripts/local.sh

**Usage:**
```bash
./scripts/local.sh
```

**Features:**
- Sets up local Docker Compose environment
- Generates development configuration
- Creates local volumes for data persistence
- Enables debug logging

## Docker Compose Configuration

### Production (`docker-compose.prod.yml`)

The production configuration includes optimizations for stability and performance:

**Key Configuration:**
```yaml
services:
  amina:
    image: vikshan/amina:latest
    restart: always
    networks:
      - amina-network
    volumes:
      - amina_data:/app/data
    environment:
      - NODE_ENV=production
      - LOG_LEVEL=info
    depends_on:
      - lavalink
      
  lavalink:
    image: ghcr.io/lavalink-devs/lavalink:latest
    restart: always
    networks:
      - amina-network
    volumes:
      - lavalink_data:/opt/Lavalink/logs
    ports:
      - "2333:2333"
      
  uptime-kuma:
    image: louislam/uptime-kuma:nightly2
    restart: always
    networks:
      - amina-network
    volumes:
      - uptime_data:/app/data
    ports:
      - "3001:3001"
```

### Development (`docker-compose.yml`)

The development configuration includes:
- Volume mounts for live code reloading
- Increased logging verbosity
- Exposed debug ports
- Healthcheck configurations

## Environment Configuration

### Required Environment Variables

Production deployments require the following environment variables to be set:

| Variable | Description | Source |
|----------|-------------|--------|
| `DISCORD_BOT_TOKEN` | Discord bot authentication token | `secrets.json` |
| `GOOGLE_AI_KEY` | Google AI/Gemini API key | `secrets.json` |
| `MONGO_CONNECTION` | MongoDB connection string | `secrets.json` |
| `LAVALINK_PASSWORD` | Lavalink server password | `app.json` |
| `NODE_ENV` | Set to `production` | `app.json` |

### Configuration File Generation

During deployment, the script generates:

**`.env` (Environment Variables)**
```bash
NODE_ENV=production
LOG_LEVEL=info
LAVALINK_HOST=lavalink
LAVALINK_PORT=2333
```

**`secrets.json` (Sensitive Data)**
```json
{
  "DISCORD_BOT_TOKEN": "your-token-here",
  "GOOGLE_AI_KEY": "your-key-here",
  "MONGO_CONNECTION": "mongodb://...",
  "LAVALINK_PASSWORD": "your-password"
}
```

## Monitoring and Health Checks

### Uptime Kuma

**Uptime-kuma** provides real-time monitoring of all services:

- **Amina Bot** - Monitored via Discord API connectivity
- **Lavalink** - HTTP health check on port 2333
- **Bot Services** - Event listener verification

**Access:** `http://your-vps-ip:3001`

### Health Check Endpoints

Services expose health check endpoints:

- **Lavalink:** `GET http://lavalink:2333/info`
- **Uptime-kuma:** `GET http://uptime-kuma:3001/api/status-page/`

## Deployment Process

### Step-by-Step Deployment

1. **Prepare Remote Server**
   ```bash
   ssh user@your-vps-ip
   curl -fsSL https://get.docker.com -o get-docker.sh
   sudo sh get-docker.sh
   sudo usermod -aG docker $USER
   ```

2. **Run Deployment Script**
   ```bash
   cd /path/to/amina
   ./scripts/vps.sh user@your-vps-ip /opt/amina
   ```

3. **Verify Deployment**
   ```bash
   docker ps
   docker logs amina
   ```

4. **Access Services**
   - **Uptime-kuma Dashboard:** http://vps-ip:3001
   - **Lavalink Info:** http://vps-ip:2333/info

### Troubleshooting

**Common Issues:**

| Issue | Solution |
|-------|----------|
| Container won't start | Check environment variables: `docker logs amina` |
| Lavalink connection failed | Verify `LAVALINK_PASSWORD` matches in config |
| MongoDB connection error | Check `MONGO_CONNECTION` string format |
| Port conflicts | Ensure ports 2333, 3001 are available |

## Backup and Recovery

### Backup Strategy

Regular backups of persistent data:

```bash
# Backup volumes
docker run --rm -v amina_data:/data -v $(pwd):/backup \
  ubuntu tar czf /backup/amina_data.tar.gz -C /data .

# Backup uptime-kuma
docker run --rm -v uptime_data:/data -v $(pwd):/backup \
  ubuntu tar czf /backup/uptime_data.tar.gz -C /data .
```

### Recovery

Restore from backup:

```bash
# Stop services
docker-compose down

# Restore volumes
docker run --rm -v amina_data:/data -v $(pwd):/backup \
  ubuntu tar xzf /backup/amina_data.tar.gz -C /data

# Restart services
docker-compose up -d
```

## Scaling and Performance

### Resource Limits

Set appropriate resource limits in production:

```yaml
services:
  amina:
    deploy:
      resources:
        limits:
          cpus: '1'
          memory: 1G
        reservations:
          cpus: '0.5'
          memory: 512M
```

### Multiple Bot Instances

For load distribution:

1. Deploy multiple Amina instances
2. Use HAProxy or nginx for load balancing
3. All instances share the same Lavalink and MongoDB
4. Uptime-kuma monitors all instances independently

## Continuous Deployment

### GitHub Actions Integration

Automate deployments on code pushes:

```yaml
name: Deploy to Production
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Deploy
        run: |
          ssh user@vps-ip 'cd /opt/amina && \
            git pull && \
            docker-compose pull && \
            docker-compose up -d'
```

## Source Files Reference

The following files were used as context for generating this page:

- docker-compose.prod.yml
- scripts/vps.sh
- docker-compose.yml
- scripts/local.sh
- lavalink/application.yml
- app.json
- package.json
