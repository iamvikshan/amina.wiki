# Mina AI - Configuration

The Mina AI configuration system provides a powerful, two-tiered approach to managing the bot's artificial intelligence capabilities. It separates global, developer-controlled settings from per-server, administrator-controlled settings. This allows for foundational control over the AI's core behavior and resource usage, while giving server admins the flexibility to tailor the AI's presence to their community's needs.

This document outlines the architecture of both configuration layers, the specific settings available at each level, and how these settings are applied during message processing to determine if and how the AI should respond.

**Sources:** src/handlers/admin/ai/index.ts, src/database/schemas/Dev.ts, src/handlers/dev/minaai/handlers.ts, src/commands/dev/sub/minaAi.ts, src/events/message/messageCreate.ts, src/data/prompt.md, types/config.d.ts

## Configuration Layers

Mina AI's configuration is split into two distinct layers:

### 1. Global Configuration (Developer Level)

These are the master settings managed by bot developers through the `/dev mina-ai` command interface. They control the fundamental aspects of the AI, such as the underlying model, token limits, and global enable/disable switches. These settings are stored in the `dev-config` collection in the database.

**Sources:** src/database/schemas/Dev.ts:37-77, src/handlers/dev/minaai/handlers.ts

### 2. Guild Configuration (Admin Level)

These are server-specific settings managed by guild administrators via the `/admin mina-ai` command interface. They allow admins to enable or disable the AI within their server, define specific channels for "free-will" interaction, and set the response mode (mention-only vs. free-will). These settings are stored within each guild's document in the database.

**Sources:** src/handlers/admin/ai/index.ts

The `aiResponderService` consumes both the global developer configuration and the specific guild's configuration to make a final decision on whether to respond to a message.

**Sources:** src/events/message/messageCreate.ts:102-105

## Global AI Configuration (Developer)

Global settings are managed by bot developers and define the core operational parameters for Mina AI across all servers. These are accessed through a developer-only command hub.

**Sources:** src/handlers/dev/minaai/handlers.ts, src/commands/dev/sub/minaAi.ts

### Schema and Data Structure

The global AI configuration is defined by the `AI_CONFIG` object within the `dev-config` schema.

**Sources:** src/database/schemas/Dev.ts:37-77

### Configuration Options

The following table details the global configuration options, their default values, and descriptions.

| Option | Type | Default Value | Description |
|--------|------|---------------|-------------|
| **globallyEnabled** | Boolean | false | A master switch to enable or disable the AI feature across all guilds. |
| **model** | String | gemini-flash-latest | The generative AI model to use for text-based responses. |
| **visionModel** | String | gemini-3-pro-preview | The generative AI model to use for vision-based tasks (image analysis). |
| **maxTokens** | Number | 1024 | The maximum number of tokens the AI can generate in a single response. |
| **timeoutMs** | Number | 20000 | The timeout in milliseconds for waiting for a response from the AI API. |
| **systemPrompt** | String | (from prompt.md) | The default system prompt that defines the AI's personality and behavior. |
| **temperature** | Number | 0.7 | Controls the randomness of responses. Lower values (0) are deterministic; higher values (1) are more creative. |
| **topP** | Number | 0.95 | Controls diversity via nucleus sampling. |

**Sources:** src/database/schemas/Dev.ts

### Managing Global Configuration

Developers can update global configuration through the developer command interface:

```
/dev mina-ai [subcommand] [options]
```

Available subcommands include:
- **config**: View current global configuration
- **set-model**: Change the generative AI model
- **set-max-tokens**: Adjust maximum token limit
- **set-timeout**: Modify API timeout duration
- **set-prompt**: Override the default system prompt
- **toggle-global**: Enable or disable the AI globally

**Sources:** src/handlers/dev/minaai/handlers.ts, src/commands/dev/sub/minaAi.ts

## Guild Configuration (Admin Level)

Server administrators can customize Mina AI behavior for their specific server through guild-level settings. These settings override global defaults for that server only.

**Sources:** src/handlers/admin/ai/index.ts

### Configuration Paths

Administrators can configure the AI through different paths:

- **Toggle Enable/Disable**: Enable or disable AI entirely for the server
- **Set Response Mode**: Choose between `mention` (requires mention) or `freewill` (responds freely)
- **Configure Channels**: Whitelist or blacklist specific channels
- **Set Response Rate**: Control the probability of responding (0-1)

**Sources:** src/handlers/admin/ai/index.ts:162-298

### Guild Configuration Schema

Guild configurations are stored within each guild's database document with the following structure:

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| **enabled** | Boolean | false | Whether AI is enabled for this guild. |
| **responseMode** | String | mention | `mention` = respond only when mentioned; `freewill` = respond to relevant messages. |
| **whitelistedChannels** | Array[String] | [] | Channel IDs where the AI can freely respond (freewill mode only). |
| **blacklistedChannels** | Array[String] | [] | Channel IDs where the AI is forbidden. |
| **responseRate** | Number | 0.5 | Probability (0-1) of responding to eligible messages in freewill mode. |
| **customSystemPrompt** | String | null | Optional guild-specific system prompt override. |

### Managing Guild Configuration

Administrators can update guild configuration using:

```
/admin mina-ai [subcommand] [options]
```

Available subcommands include:
- **config**: View current guild configuration
- **toggle**: Enable or disable AI for the guild
- **set-mode**: Change response mode (mention/freewill)
- **whitelist**: Add/remove channels from whitelist
- **blacklist**: Add/remove channels from blacklist
- **set-rate**: Adjust response probability

**Sources:** src/handlers/admin/ai/index.ts

## AI Response Logic

The decision for the AI to respond to a message is handled by the `aiResponderService` during the `messageCreate` event. It aggregates both global and guild-level configurations.

**Sources:** src/events/message/messageCreate.ts:102-106

### Response Decision Process

1. **Check Global Enable**: Is the AI globally enabled by developers?
2. **Check Guild Enable**: Is the AI enabled for this specific guild?
3. **Check Blacklist**: Is the message channel blacklisted?
4. **Check Response Mode**: 
   - If `mention` mode: Only respond if the bot is mentioned
   - If `freewill` mode: Check if channel is whitelisted and apply response rate
5. **Generate Response**: If all checks pass, generate and send the AI response

**Sources:** src/events/message/messageCreate.ts:102-106

## System Prompt

The AI's personality is defined by a default system prompt stored in `src/data/prompt.md`. This prompt instructs the AI to act as "mina," a sharp, blunt, and energetic guardian companion. It sets strict rules for her voice, including:

- Using all lowercase
- Preferring "mina" over "Amina"
- Using Gen Z slang and casual language
- Being witty and sarcastic
- Showing care despite the sharp exterior

**Sources:** src/data/prompt.md

### Overriding the System Prompt

The default system prompt can be overridden at two levels:

**Global Override (Developer):**
- Use `/dev mina-ai set-prompt` to replace the default for all servers
- Useful for major personality or behavior changes

**Guild Override (Admin):**
- Use `/admin mina-ai set-prompt` to customize personality for specific servers
- Useful for community-specific AI behavior

Both overrides respect the formatting constraints but allow for personality customization.

## Configuration Examples

### Example 1: Basic Setup (Developer)

```
/dev mina-ai config
# Shows current global settings

/dev mina-ai toggle-global
# Enables AI globally

/dev mina-ai set-max-tokens 1500
# Increases max response length
```

### Example 2: Guild-Specific Customization (Admin)

```
/admin mina-ai toggle
# Enable AI for this guild

/admin mina-ai set-mode freewill
# Allow AI to respond without mention

/admin mina-ai whitelist #general
# Allow freewill responses in #general

/admin mina-ai set-rate 0.7
# Set 70% chance of responding to eligible messages
```

### Example 3: Restricted Guild Setup (Admin)

```
/admin mina-ai set-mode mention
# Require mentions to get responses

/admin mina-ai set-prompt "You are a helpful assistant"
# Custom personality for this guild
```

## Troubleshooting Configuration

### AI Not Responding

1. Check if globally enabled: `/dev mina-ai config`
2. Check if guild enabled: `/admin mina-ai config`
3. Verify channel isn't blacklisted
4. Verify in mention mode the bot was actually mentioned
5. If in freewill mode, send more messages (response rate may be low)

### Response Rate Too Low

1. Check guild response rate: `/admin mina-ai config`
2. Increase it: `/admin mina-ai set-rate [0-1]`
3. Example: `/admin mina-ai set-rate 0.9` (90% response rate)

### Response Too Long

1. Check max tokens: `/dev mina-ai config`
2. Reduce if needed: `/dev mina-ai set-max-tokens 512`

### Response Taking Too Long

1. Check timeout: `/dev mina-ai config`
2. Reduce if needed: `/dev mina-ai set-timeout 10000` (10 seconds)

## Source Files Reference

The following files were used as context for generating this page:

- src/handlers/admin/ai/index.ts
- src/database/schemas/Dev.ts
- src/handlers/dev/minaai/handlers.ts
- src/commands/dev/sub/minaAi.ts
- src/events/message/messageCreate.ts
- src/data/prompt.md
- types/config.d.ts
