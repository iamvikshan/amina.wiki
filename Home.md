# Welcome to the Amina Wiki

Amina is an open-source, multipurpose Discord bot built with TypeScript and Discord.js. Described as a "guardian companion," Amina is designed not just to moderate servers but to protect and enrich communities with a unique personality. Unlike typical bots, Amina is given a "heart," which translates to a sharp, energetic, and sometimes sassy persona, making interactions more engaging. The project aims to provide a comprehensive solution for server management, combining robust defense protocols with entertainment and utility features.

This wiki serves as a central hub for understanding Amina's architecture, features, and deployment. Whether you are looking to contribute to the project, self-host your own instance, or simply understand how it works, this documentation provides the necessary technical details derived directly from the source code.

**Sources:** README.md, package.json

## Core Features

Amina's functionality is categorized into three main areas, providing a balanced suite of tools for any Discord server.

| Category | Description | Key Features |
|----------|-------------|--------------|
| **Defense Protocols** | Moderation and administrative tools to protect communities from spam, toxicity, and chaos. | Web Dashboard, Automated Defense (anti-spam, anti-raid), Moderation Tools (ban, kick, mute), Ticket System, Role Management. |
| **Morale Operations** | Entertainment features designed to create joy and keep the community engaged. | High-Quality Audio Playback, Mini-Games, Anime Reactions, Image Manipulation, Economy System. |
| **Intelligence Reports** | Utility features that provide valuable information and break down communication barriers. | Server Analytics, Invite Tracking, Suggestion System, Multi-Language Support, Weather & Translation services. |

**Sources:** README.md

## Architecture Overview

Amina is built on a modern technology stack, emphasizing type safety and maintainability. The project is containerized for straightforward deployment.

- **Runtime**: Bun
- **Language**: TypeScript
- **Framework**: Discord.js v14
- **Database**: MongoDB with Mongoose ODM
- **AI**: Google Generative AI (Gemini)
- **Vector Database**: Upstash Vector for AI memory
- **Error Tracking**: Honeybadger

**Sources:** package.json, src/config/config.ts

## Mina AI - The Core Personality

The heart of Amina is its AI persona, "mina." This is not just a chatbot; it's a character with a defined personality, voice, and set of rules that govern its interactions. This persona is meticulously defined in the system prompt.

**Sources:** src/data/prompt.md, src/database/schemas/Dev.ts

### AI Personality

Mina's personality is designed to be sharp, blunt, and secretly caring. She prefers to be called "mina" and dislikes being called "Amina" or "bot."

| Rule | Description |
|------|-------------|
| **One Sentence** | Replies are almost always a single, short sentence. |
| **All Lowercase** | No capital letters are used, ever. |
| **Call me mina** | Corrects users who call her "Amina." Avoids "As an AI..." disclaimers. |
| **Slang is obvious** | Uses Gen Z and common internet slang naturally. |
| **No Emojis** | Uses ASCII emoticons (`:p`, `(¬_¬)`) rarely, only when emotions spike. |

**Sources:** src/data/prompt.md

### AI Responder Service

The `AiResponderService` is the brain behind mina's interactions. It determines when and how the AI should respond to user messages.

**Sources:** src/services/aiResponder.ts

## Configuration

### Static Configuration

The `src/config/config.ts` file contains static configuration values that are loaded at runtime.

| Section | Purpose |
|---------|---------|
| **BOT** | Core bot settings like developer IDs and support server links. |
| **AI** | Configuration for the Gemini API integration and AI behavior. |
| **PERMISSIONS** | Default permission levels for various user roles. |
| **MESSAGES** | Pre-defined message templates and responses. |

**Sources:** src/config/config.ts

### Environment Variables

Amina requires several environment variables to function correctly. These should be set on the deployment platform.

| Variable | Description | Required |
|----------|-------------|----------|
| **BOT_TOKEN** | The Discord bot token. | Yes |
| **MONGO_CONNECTION** | The connection string for MongoDB. | Yes |
| **GEMINI_API_KEY** | API key for Google Generative AI (Gemini). | Yes |
| **UPSTASH_VECTOR_URL** | Endpoint URL for Upstash Vector DB. | Yes |
| **UPSTASH_VECTOR_TOKEN** | Authentication token for Upstash Vector DB. | Yes |
| **GITHUB_TOKEN** | GitHub Personal Access Token (for changelog fetching). | No |
| **HONEYBADGER_API_KEY** | API key for Honeybadger error tracking. | No |

## Deployment

### VPS Deployment with Docker

For production deployments, Amina can be deployed on a VPS using Docker. The deployment process is automated via the `scripts/vps.sh` script, which handles:

1. Installing system dependencies
2. Setting up Docker and Docker Compose
3. Cloning the repository
4. Building Docker images
5. Starting the bot with proper environment configuration
6. Setting up systemd service for auto-restart

**Sources:** scripts/vps.sh

### Heroku Deployment

Amina can be deployed to Heroku using the configuration provided in `app.json`. It specifies the use of the `heroku-buildpack-bun` buildpack and defines the necessary environment variables.

**Sources:** app.json

## Key Commands

The `/bot` command group provides essential information and utilities related to the bot itself.

| Subcommand | Description |
|------------|-------------|
| `invite` | Provides links to invite the bot, join the support server, and access the dashboard. |
| `stats` | Shows detailed statistics about the bot, including server count, user count, and memory usage. |
| `uptime` | Displays how long the bot has been online. |
| `donate` | Shows links to support the project via Ko-fi, GitHub Sponsors, or Patreon. |
| `docs` | Provides a link to the official documentation. |
| `ping` | Measures the bot's WebSocket latency to Discord. |
| `changelog` | Fetches and displays the two most recent updates from the project's CHANGELOG.md on GitHub. |

**Sources:** src/commands/bot/bot.ts

## Source Files Reference

The following files were used as context for generating this wiki:

- README.md
- app.json
- package.json
- src/config/config.ts
- src/data/prompt.md
- src/services/aiResponder.ts
- scripts/vps.sh
- src/commands/bot/bot.ts
- src/events/message/messageCreate.ts
- src/database/schemas/Dev.ts
- types/config.d.ts
- src/handlers/guild.ts
- src/commands/admin/settings/status.ts
