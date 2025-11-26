# Quick Start (Self-Hosting)

This guide provides instructions for deploying a self-hosted instance of the Amina bot. The primary deployment method uses Docker and Docker Compose to orchestrate the necessary services, including the bot itself, a Lavalink server for music playback, and an Uptime Kuma instance for monitoring.

Self-hosting is intended for users with technical knowledge of Docker, server management, and environment configuration. For most users, the official hosted version is recommended as it is always up-to-date and requires no setup.

**Sources:** README.md, scripts/local.sh, scripts/vps.sh

## Prerequisites

Before starting the deployment, ensure the following tools are installed on your host system. The deployment scripts will check for these prerequisites and exit if they are not found.

- **Git**: For cloning the repository and managing version control.
- **Docker**: For containerization of services.
- **Docker Compose**: For managing the multi-container application.
- **Sudo access**: Required for managing Docker commands on Linux systems.
- **At least 2GB RAM**: Minimum recommended for running all services comfortably.

**Sources:** scripts/local.sh, scripts/vps.sh

## Deployment Methods

### Local Development Deployment

For development and testing on your local machine:

```bash
curl -fsSL https://raw.githubusercontent.com/iamvikshan/amina/refs/heads/main/scripts/local.sh | bash
```

This script will:
1. Check for prerequisites (git, docker, docker-compose)
2. Clone the Amina repository to `~/amina`
3. Create necessary configuration files
4. Pull Docker images for Amina, Lavalink, and Uptime Kuma
5. Start all services in background

### VPS Deployment

For production deployment on a Virtual Private Server:

```bash
curl -fsSL https://raw.githubusercontent.com/iamvikshan/amina/refs/heads/main/scripts/vps.sh | bash
```

This script will:
1. Validate prerequisites and system resources
2. Install Docker and Docker Compose (if not present)
3. Clone the repository to a specified directory (default: `~/amina`)
4. Configure systemd service for auto-restart on reboot
5. Set up proper file permissions and security settings
6. Start all services as system services

**Sources:** scripts/local.sh, scripts/vps.sh, app.json

## Final Directory Structure

After a successful deployment, the specified deployment directory (default: `~/amina`) will have the following structure:

```
~/amina/
  ├── docker-compose.yml
  ├── .env
  ├── lavalink-entrypoint.sh
  └── lavalink/
      └── application.yml
```

This structure separates the core configuration from the application logic, which is pulled via Docker images.

**Sources:** scripts/local.sh:189-197, scripts/vps.sh:267-275

## Configuration

Proper configuration is critical for the bot to function. The deployment scripts set up the necessary files, but you must populate them with your own secrets and settings.

### Environment Variables (.env)

The `.env` file contains secrets and essential configuration for the bot. It is created from `.env.example` if it doesn't already exist in the deployment directory. The following variables are required:

| Variable | Description | Required |
|----------|-------------|----------|
| **BOT_TOKEN** | Your Discord bot token from the developer portal. | Yes |
| **MONGO_CONNECTION** | Connection URL for your MongoDB Atlas or self-hosted instance. | Yes |
| **GEMINI_API_KEY** | API key for Google Generative AI (Gemini). | Yes |
| **UPSTASH_VECTOR_URL** | Endpoint URL for Upstash Vector database. | Yes |
| **UPSTASH_VECTOR_TOKEN** | Authentication token for Upstash Vector. | Yes |
| **LAVALINK_PASSWORD** | Password for Lavalink server authentication. | Yes |
| **GITHUB_TOKEN** | GitHub Personal Access Token (for changelog fetching). | No |
| **HONEYBADGER_API_KEY** | API key for Honeybadger error tracking. | No |
| **OPENAI_API_KEY** | API key for OpenAI or compatible service for AI commands. | No |
| **STRAPI_URL** | URL for Strapi CMS (if using content management features). | No |
| **STRANGE_API_KEY** | API key for strangeapi.xyz. | No |
| **LOGS_WEBHOOK** | Discord webhook URL for application logs. | No |

### Docker Compose Configuration

The `docker-compose.yml` file orchestrates all services. The deployment script generates this automatically with proper networking and volume management. Key services include:

- **Amina Bot**: Main Discord bot service running on the Bun runtime
- **Lavalink**: Music playback server for audio streaming
- **Uptime Kuma**: Monitoring and alerting dashboard
- **MongoDB** (external): Database for persistence (not containerized by default)

**Sources:** scripts/vps.sh:10-16, scripts/vps.sh:152-154, app.json:9-13

## Post-Deployment

Once the deployment script finishes, it will output a list of next steps. You must complete these to get your bot online.

### Review Configurations

Verify all generated configuration files:

```bash
cat ~/amina/docker-compose.yml
cat ~/amina/lavalink/application.yml
# Verify server.password is set

cat ~/amina/.env
# Fill in all required variables
```

### Start Services

Navigate to the deployment directory and start the containers in detached mode:

```bash
cd ~/amina
sudo docker-compose up -d
```

### Check Status

Verify that all containers are running:

```bash
sudo docker-compose ps
```

### View Logs

Tail the logs for all services to check for errors:

```bash
sudo docker-compose logs -f
```

To view logs for a specific service:

```bash
sudo docker-compose logs -f amina
sudo docker-compose logs -f lavalink
sudo docker-compose logs -f uptime-kuma
```

### Access Uptime Kuma

The monitoring dashboard will be available at `http://<your-vps-ip>:3001`.

**Sources:** scripts/local.sh:200-225, scripts/vps.sh:278-303

## Troubleshooting

### Service Won't Start

Check the logs for specific error messages:

```bash
sudo docker-compose logs amina
```

Common issues:
- Missing or incorrect environment variables in `.env`
- Port conflicts (ensure ports 3000, 3001, 2333 are available)
- Insufficient disk space

### Bot Not Responding

Verify the bot is running and connected:

```bash
sudo docker-compose ps  # Should show 'Up' status
sudo docker-compose logs -f amina | grep -i "connected\|ready"
```

### Lavalink Connection Issues

Check that the Lavalink password matches in both:
- `.env` file (LAVALINK_PASSWORD)
- Bot configuration

### MongoDB Connection Errors

Verify your MongoDB connection string:
- Ensure your IP is whitelisted in MongoDB Atlas
- Check that the password doesn't contain special characters (or URL-encode them)
- Verify the database name is correct

## Managing the Bot

### Stop Services

```bash
sudo docker-compose down
```

### Restart Services

```bash
sudo docker-compose restart
```

### Update Bot

To pull the latest Amina image:

```bash
sudo docker-compose pull amina
sudo docker-compose up -d amina
```

### View Real-time Logs

Monitor the bot in real-time:

```bash
sudo docker-compose logs -f amina --tail=50
```

### SSH Access to Bot Container

For debugging, access the bot container:

```bash
sudo docker-compose exec amina sh
```

## Source Files Reference

The following files were used as context for generating this page:

- scripts/local.sh
- scripts/vps.sh
- README.md
- app.json
- package.json
- src/config/config.ts
