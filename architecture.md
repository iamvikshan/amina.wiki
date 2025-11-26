# System Architecture Overview

Amina is a multipurpose Discord bot built on Node.js using the discord.js library and written in TypeScript. The architecture is modular and event-driven, designed to handle various features like moderation, music playback, giveaways, and an advanced AI responder. The system relies on MongoDB for data persistence, managed via Mongoose schemas.

The core of the application is the `BotClient` class, which extends the standard discord.js `Client`. It is responsible for initializing services, loading event handlers and commands, and managing connections to external services like Lavalink for music and Google AI for the responder. Configuration is split between static files and a runtime database collection.

**Sources:** src/structures/BotClient.ts, src/config/config.ts, src/database/schemas/Dev.ts, src/services/aiResponder.ts, package.json, src/commands/bot/bot.ts, types/schemas.d.ts, src/helpers/BotUtils.ts, src/handlers/minaai/memories.ts

## Bot Client Architecture

The `BotClient` class is the central hub for all bot operations and system management.

**Sources:** src/structures/BotClient.ts:38-301

### Core Responsibilities

**Initialization:**
- Sets up Discord.js client with intents for message content, guild members, and direct messages
- Initializes service layer (AI Responder, Memory Service, Rate Limiting)
- Establishes MongoDB connection via Mongoose
- Loads environment variables and application configuration

**Event Management:**
- Dynamically loads event handlers from `src/events/` directory
- Registers guild-specific event listeners
- Handles bot lifecycle events (ready, error, warn, etc.)

**Command System:**
- Dynamically loads slash commands from `src/commands/` directory
- Registers context menu commands
- Maintains command metadata for rate limiting and permission checks

**Service Coordination:**
- Manages lifecycle of singleton services
- Handles service initialization and teardown
- Coordinates inter-service communication

### Properties and Methods

**Key Methods:**
- `initialize()` - Main initialization function that sets up everything
- `loadEvents()` - Dynamically loads event handlers from filesystem
- `loadCommands()` - Dynamically loads slash commands and context menus
- `destroyConnections()` - Cleanup method for graceful shutdown

**Key Properties:**
- `services` - Map of singleton service instances
- `commands` - Collection of slash commands
- `contextMenus` - Collection of context menu commands
- `config` - Application configuration object

## Application Startup and Module Loading

The bot initializes by creating an instance of `BotClient`, which then proceeds to load events, commands, and context menus from the filesystem. This dynamic loading allows for modular development and easy extension.

**Sources:** src/structures/BotClient.ts:114-227

### Startup Sequence

The initialization process follows these steps:

1. **Client Creation**: Create new `BotClient` instance with Discord intents
2. **Configuration Loading**: Read static config and environment variables
3. **Database Connection**: Establish MongoDB connection
4. **Event Loading**: Scan `src/events/` and register all event handlers
5. **Command Loading**: Scan `src/commands/` and register all slash commands
6. **Context Menu Loading**: Scan context menu handlers and register them
7. **Service Initialization**: Create singleton instances of AI Responder, Memory Service, etc.
8. **Bot Login**: Call `client.login(BOT_TOKEN)` to connect to Discord
9. **Ready Event**: Bot announces readiness and syncs application commands with Discord

### Module Discovery Pattern

The bot uses a filesystem-based module discovery pattern:

```typescript
// Events are loaded from src/events/*.ts
// Each file exports a default function: (client: BotClient) => void

// Commands are loaded from src/commands/**/*.ts
// Each file exports SlashCommandBuilder and execute function

// Context Menus are loaded from src/contextMenus/**/*.ts
// Each file exports ContextMenuCommandBuilder and execute function
```

This pattern enables developers to add new features by simply creating new files in the appropriate directories.

## Configuration Management

Configuration is handled through a combination of static files and a database collection.

**Sources:** src/config/config.ts, src/database/schemas/Dev.ts, app.json, types/config.d.ts

### Static Configuration (config.ts)

Contains non-sensitive, default application settings for modules like Music, AI, Economy, and embed colors. These settings don't change at runtime and are baked into the application.

**Typical Static Config Includes:**
- Module enable/disable flags
- Default embed colors
- Music player settings
- Economy system defaults
- Command prefixes

### Secrets (secrets.ts / environment variables)

Manages sensitive information such as `BOT_TOKEN`, `MONGO_CONNECTION`, and various API keys. This is managed through environment variables in production.

**Sensitive Secrets:**
- Discord bot token
- MongoDB connection string
- Google Generative AI API key
- Lavalink server credentials
- Other third-party API keys

### Developer Configuration (Dev.ts schema)

A dedicated MongoDB collection (`dev-config`) stores runtime-configurable settings that can be changed by developers without restarting the bot. This includes the bot's presence (status), global AI settings, and cached bot statistics.

**Dynamic Configuration Includes:**
- Bot presence/status
- Global AI settings (model, max tokens, timeout)
- Feature flags
- Cached statistics
- Rate limiting configuration

## Service Architecture

The bot employs a service-oriented architecture for its complex features, notably the AI responder.

### AI Responder Service

The `AiResponderService` is responsible for all AI-based interactions. It determines when the bot should respond to a message, constructs a contextually-aware prompt, and generates a response using Google's Generative AI.

**Sources:** src/services/aiResponder.ts

**Core Logic:**

1. **shouldRespond(message)** - Analyzes an incoming message to decide if the bot should generate a response:
   - Checks if the author is a bot
   - Verifies user's `ignoreme` preference
   - Checks global and guild-level AI enablement
   - Determines if message is in a DM, "free-will" channel, or direct mention

2. **handleMessage(message, mode)** - Orchestrates response generation:
   - Shows typing indicator
   - Applies rate limits
   - Fetches conversation history, participant profiles, and relevant memories
   - Detects and processes media attachments
   - Calls the Google AI client to generate response
   - Handles AI-triggered function calls (commands)
   - Sends final response and stores new memories

### Memory Service

The memory system enables context-aware AI responses by maintaining long-term conversation history and user preferences.

**Key Features:**
- Automatic memory extraction from conversations
- Semantic vector storage in Upstash
- Metadata persistence in MongoDB
- User privacy controls and deletion requests

### Rate Limiting Service

Ensures fair usage and prevents abuse through configurable rate limiting per user, guild, and globally.

## Message Handling Pipeline

The event-driven architecture processes Discord messages through a defined pipeline:

### messageCreate Event Flow

1. **Event Trigger**: Message arrives in Discord
2. **Eligibility Check**: `shouldRespond()` evaluates if response is warranted
3. **Rate Limit Check**: Verify user/guild hasn't exceeded limits
4. **Context Gathering**: Fetch conversation history, user profiles, memories
5. **Prompt Construction**: Build system prompt with context
6. **AI Generation**: Call Generative AI with full prompt
7. **Response Processing**: Apply post-processing rules (formatting, limits)
8. **Memory Storage**: Extract and store memorable information
9. **Reply Sending**: Post response to Discord

### Error Handling

The pipeline includes error handling at each stage:
- Graceful degradation if services are unavailable
- Circuit breaker pattern for API failures
- Logging for debugging and monitoring
- User-friendly error messages

## Module Organization

The codebase is organized by function:

```
src/
├── commands/           # Slash command implementations
├── events/             # Discord event handlers
├── contextMenus/       # Context menu commands
├── services/           # Business logic services
├── handlers/           # Event-specific handlers
├── structures/         # Core classes (BotClient, etc.)
├── database/           # Mongoose schemas and models
│   └── schemas/        # Schema definitions
├── config/             # Configuration files
└── helpers/            # Utility functions
```

Each module type follows a consistent pattern for easy discovery and loading.

## Data Models

### Discord Data Models

- **User** - Discord user with preferences and settings
- **Guild** - Discord server with configuration
- **Channel** - Discord channel with settings
- **Message** - Discord message with content and context

### Application Data Models

- **Dev Config** - Runtime-configurable settings (MongoDB)
- **User Preferences** - User-specific settings like `ignoreme` flag
- **Guild Settings** - Per-guild AI and feature settings
- **AI Memory** - Stored conversation memories with vectors (MongoDB + Upstash Vector)
- **Rate Limits** - Per-user/guild rate limit state

## Deployment and Operations

### Environment Setup

The bot requires the following environment variables:

```
BOT_TOKEN              # Discord bot token
MONGO_CONNECTION       # MongoDB connection string
GOOGLE_API_KEY        # Google Generative AI API key
LAVALINK_HOST         # Lavalink server hostname
LAVALINK_PORT         # Lavalink server port
UPSTASH_VECTOR_URL    # Upstash Vector database URL
UPSTASH_VECTOR_TOKEN  # Upstash Vector API token
```

### Service Dependencies

- **Discord**: Discord API for bot communication
- **MongoDB**: Data persistence
- **Lavalink**: Music playback
- **Google Generative AI**: AI responses
- **Upstash Vector**: Vector database for memory retrieval

### Monitoring and Logging

The bot includes structured logging for debugging and monitoring:
- Event logs for lifecycle
- Command execution logs
- Error logs with stack traces
- Service health checks

## Performance Considerations

### Optimization Strategies

- **Event-Driven Architecture**: Async/await pattern prevents blocking
- **Service Caching**: Reduced database queries through caching
- **Memory Management**: Proper cleanup and garbage collection
- **Rate Limiting**: Prevents system overload
- **Circuit Breakers**: Protects against cascading failures

### Scalability

The modular architecture allows for:
- Horizontal scaling through multiple bot instances
- Service separation for independent scaling
- Database indexing for query optimization
- Connection pooling for efficient resource use

## Development Workflow

### Adding a New Feature

1. **Create command/event**: Add file to appropriate `src/` directory
2. **Follow naming conventions**: File names match command/event names
3. **Implement handler**: Write business logic
4. **Register in BotClient**: Dynamic loading picks it up automatically
5. **Test**: Run bot in development environment
6. **Deploy**: Changes are automatically loaded on next startup

### Testing

The bot supports various testing approaches:
- Unit testing for service logic
- Integration testing with Discord test servers
- End-to-end testing of full workflows
- Performance testing for resource usage

## Source Files Reference

The following files were used as context for generating this page:

- src/structures/BotClient.ts
- src/config/config.ts
- src/database/schemas/Dev.ts
- src/services/aiResponder.ts
- package.json
- src/commands/bot/bot.ts
- types/schemas.d.ts
- src/helpers/BotUtils.ts
- src/handlers/minaai/memories.ts
