# Configuration

The configuration system for Amina is a multi-layered architecture designed for flexibility, security, and ease of management. It separates static application settings, sensitive secrets, dynamic runtime configurations, and external service settings. This approach allows developers to manage default behaviors, secure API keys, and adjust bot settings on-the-fly without requiring a full redeployment.

The core components of the configuration are the static `config.ts`, the environment-aware `secrets.ts`, the dynamic `dev-config` database schema, and service-specific files like Lavalink configuration.

**Sources:** src/config/config.ts, src/config/secrets.ts, types/config.d.ts, lavalink/application.yml, src/database/schemas/Dev.ts, app.json

## Static Configuration

Static configuration is managed in `src/config/config.ts`. This file contains non-sensitive, default values and feature flags that are consistent across all deployments. It defines the core behavior of various bot modules like AI, Music, Economy, and Moderation.

**Sources:** src/config/config.ts, types/config.d.ts

### Key Configuration Objects

The `config.ts` file exports a main `config` object, which is broken down into several sub-objects for different modules.

| Object | Description |
|--------|-------------|
| **BOT** | Core bot information like developer IDs, support server link, and dashboard URL. |
| **AI** | Default settings for the Gemini AI, including model names, token limits, and temperature. |
| **SERVER** | Server-related settings, such as the health check port. |
| **INTERACTIONS** | Flags to enable or disable slash commands and context menus, and to control global registration. |
| **MUSIC** | Configuration for the music module, including Lavalink node details, idle time, and default volume. |
| **ECONOMY** | Settings for the economy system, such as currency symbol and daily coin amounts. |
| **EMBED_COLORS** | A centralized theme palette for consistent embed colors across the bot. |
| **MODERATION** | Feature flag and embed colors for moderation actions like ban, kick, and timeout. |
| **STATS** | Settings for the statistics and leveling system. |

**Sources:** src/config/config.ts, types/config.d.ts

## Environment Variables (Secrets)

Sensitive data is managed through environment variables via the `src/config/secrets.ts` file. This file reads from `process.env` and provides a typed interface for accessing secrets throughout the application.

**Sources:** src/config/secrets.ts:3-33

### Core Secrets

The `Secrets` interface defines the structure for all sensitive data.

| Variable | Description | Required | Source |
|----------|-------------|----------|--------|
| **BOT_TOKEN** | The Discord bot token. | Yes | app.json |
| **MONGO_CONNECTION** | The connection string for the MongoDB database. | Yes | app.json |
| **LOGS_WEBHOOK** | A Discord webhook URL for sending error logs. | Yes | app.json |
| **GEMINI_KEY** | API key for Google Gemini (for AI features). | No | types/config.d.ts |
| **UPSTASH_VECTOR** | API token for Upstash Vector database (for AI memory). | No | types/config.d.ts |
| **GH_TOKEN** | GitHub token for accessing the GitHub API (e.g., for changelogs). | No | app.json |
| **LAVALINK_NODES** | A JSON array of Lavalink node connection details. | Yes | secrets.ts |

**Sources:** app.json:5-40, types/config.d.ts:100-123, src/config/secrets.ts:20-31

## Dynamic Database Configuration

For settings that need to be changed at runtime without redeploying the bot, Amina uses a `dev-config` document stored in MongoDB. This allows server administrators to tweak bot behavior dynamically through commands or the dashboard.

The `dev-config` schema stores:
- **AI Configuration**: Model selection, token limits, and personality traits
- **Feature Flags**: Enable/disable specific bot features
- **Moderation Settings**: Punishment durations, escalation rules
- **Economy Settings**: Custom coin rates, shop items
- **Music Settings**: Volume limits, queue size restrictions

### AI Configuration (ai_config)

The `AI_CONFIG` object within the `dev-config` schema is particularly important as it allows for live tuning of the AI's behavior.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| **globallyEnabled** | Boolean | false | Master switch to enable or disable the AI feature. |
| **model** | String | gemini-flash-latest | The primary Gemini model for text generation. |
| **visionModel** | String | gemini-3-pro-preview | The Gemini model used for analyzing images. |
| **maxTokens** | Number | 1024 | The maximum number of tokens in a generated response. |
| **timeoutMs** | Number | 20000 | The timeout for AI API requests in milliseconds. |
| **systemPrompt** | String | (from prompt.md) | The base instructions given to the AI model. |
| **temperature** | Number | 0.7 | Controls randomness in responses (0-1). |
| **topP** | Number | 0.95 | Controls diversity of token selection. |

**Sources:** src/database/schemas/Dev.ts:7-104

### Moderation Configuration

The moderation settings allow fine-tuning of punishment escalations and thresholds:

| Field | Type | Description |
|-------|------|-------------|
| **warningThreshold** | Number | Warnings before automatic mute/kick |
| **muteEscalation** | Array | Automatic mute duration progression |
| **kickThreshold** | Number | Mutes before automatic kick |
| **banThreshold** | Number | Kicks before automatic ban |
| **spamThreshold** | Number | Messages per minute to trigger spam detection |

### Economy Configuration

Economy system can be customized per server:

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| **currencySymbol** | String | 💰 | Symbol used for currency |
| **dailyCoins** | Number | 100 | Daily coin allowance |
| **workReward** | Number | 50 | Coins earned per work command |
| **gamblingMultiplier** | Number | 2.5 | Multiplier for gambling rewards |

## Service-Specific Configuration

### Lavalink Configuration (lavalink/application.yml)

The Lavalink server (used for music playback) requires its own configuration file. Key settings include:

- **Server Port**: 2333 (configurable)
- **Server Password**: Should match `LAVALINK_PASSWORD` in `.env`
- **Filters**: Audio processing capabilities (equalizer, bassboost, etc.)
- **YouTube API Key**: For YouTube track searching

### MongoDB Connection Settings

The bot uses MongoDB for data persistence. Connection string format:

```
mongodb+srv://username:password@cluster.mongodb.net/dbname?retryWrites=true&w=majority
```

**Best Practices:**
- Use MongoDB Atlas for production deployments
- Enable IP whitelist to restrict access
- Use strong, unique passwords
- Enable authentication and encryption in transit
- Keep connection strings in environment variables, never in code

### Heroku Deployment Configuration (app.json)

The `app.json` file defines the bot's deployment configuration on Heroku, including:

- **Build Packs**: Uses `heroku-buildpack-bun` for Bun runtime
- **Required Environment Variables**: Specifies which secrets must be set
- **Process Types**: Defines the `web` dyno that runs the bot

**Sources:** src/config/secrets.ts, src/config/secrets.ts:3-33, src/config/config.ts, app.json:5-40

## Configuration Hierarchy

The configuration system operates in the following order of precedence (highest to lowest):

1. **Dynamic Database Config** (`dev-config` from MongoDB) - Can be changed at runtime via commands
2. **Environment Variables** (`.env` or deployment platform) - Set during deployment
3. **Static Config** (`src/config/config.ts`) - Hardcoded defaults

This means that environment variables override static defaults, and database configs override both. This hierarchy allows for:
- Safe defaults in the codebase
- Deployment-specific overrides via environment
- Runtime adjustments via database without redeployment

## Accessing Configuration in Code

### Static Configuration

```typescript
import { config } from '@/config/config';

console.log(config.BOT.devIds);
console.log(config.AI.model);
console.log(config.EMBED_COLORS.success);
```

### Secrets (Environment Variables)

```typescript
import { secret } from '@/config/secrets';

const token = secret('BOT_TOKEN');
const mongoUrl = secret('MONGO_CONNECTION');
```

### Dynamic Configuration

```typescript
// From database
const devConfig = await DevConfig.findOne();
const aiSettings = devConfig.ai_config;

console.log(aiSettings.globallyEnabled);
console.log(aiSettings.maxTokens);
```

## Best Practices for Configuration

1. **Never commit secrets** - Use `.env.example` as a template
2. **Keep defaults safe** - Don't set overpowered defaults in `config.ts`
3. **Use type safety** - Leverage TypeScript for configuration types
4. **Document settings** - Add comments explaining each config option
5. **Version control safely** - Only commit non-sensitive files
6. **Validate configuration** - Check for required variables on startup
7. **Use environment-specific configs** - Different settings for dev vs. production

## Source Files Reference

The following files were used as context for generating this page:

- src/config/config.ts
- src/config/secrets.ts
- types/config.d.ts
- lavalink/application.yml
- src/database/schemas/Dev.ts
- app.json
