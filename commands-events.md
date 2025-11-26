# Command and Event Handling

The command and event handling system is the core of Amina's interactivity. It provides a modular and extensible architecture for loading Discord events, processing application commands (slash commands and context menus), and routing component interactions like buttons and select menus. The system is designed to be file-based, where each command and event handler resides in its own file within a structured directory layout, allowing for easy management and hot-reloading capabilities.

At the center of this system is the `BotClient` class, which orchestrates the loading of all commands and events during startup. All interactions from Discord are funneled through a single `interactionCreate` event handler, which acts as a master router, delegating tasks to specialized sub-handlers based on the interaction type and its `customId`. This design ensures a centralized, organized, and efficient way to manage the bot's responses to user actions.

**Sources:** src/events/interactions/interactionCreate.ts, src/structures/BotClient.ts, types/commands.d.ts, src/structures/CommandCategory.ts, src/commands/bot/bot.ts, src/commands/utility/help.ts

## Core Structures

The system is built upon several key structures that define how commands are created, categorized, and managed.

**Sources:** src/structures/BotClient.ts:71-263

### BotClient Class

The `BotClient` class, extending Discord.js's `Client`, is the main entry point for the application. It is responsible for initializing command collections, loading all handlers from the filesystem, and registering them with Discord.

**Key Properties and Methods:**

- **slashCommands**: A `Collection` that stores all loaded slash commands, mapping command names to their data objects.
- **contextMenus**: A `Collection` for storing context menu commands.
- **loadEvents(directory)**: Recursively reads a directory to find and register event listeners (e.g., `interactionCreate`, `messageCreate`).
- **loadCommands(directory)**: Recursively reads a directory to find command files, validates them, and loads them into the `slashCommands` collection.
- **loadContexts(directory)**: Loads context menu command files into the `contextMenus` collection.

### CommandData Interface

Each command file exports a `CommandData` object that defines the command's behavior, permissions, and metadata:

```typescript
interface CommandData {
  name: string                    // Command name
  description: string             // Short description
  category: CommandCategory       // Command category
  botPermissions?: PermissionResolvable[]  // Required bot permissions
  userPermissions?: PermissionResolvable[] // Required user permissions
  slashCommand: {
    enabled: boolean              // Whether slash command is enabled
    options?: ApplicationCommandOption[]   // Subcommands/options
    defaultMemberPermissions?: Permissions // Who can use command
  }
  contextMenu?: boolean           // Enable context menu variant
  execute: (interaction) => Promise<void>  // Execution function
}
```

### CommandCategory Enum

Commands are organized into logical categories for the help system and organization:

- **INFO** - Information commands (bot stats, help, etc.)
- **ADMIN** - Server administration
- **MODERATION** - Moderation tools
- **AI** - AI-related commands
- **UTILITY** - Utility commands
- **ECONOMY** - Economy system commands
- **MUSIC** - Music player commands
- **FUN** - Fun/entertainment commands

**Sources:** src/structures/CommandCategory.ts

## Component Interaction Routing

A key architectural pattern is the use of prefixed `customId`s for components. This allows the `interactionCreate` router to delegate to modular handlers without a giant switch statement for every single button.

| customId Prefix | Handler Module | Description |
|-----------------|----------------|-------------|
| `admin:btn:*`, `admin:menu:*` | adminHandler | Server administration settings |
| `dev:btn:*`, `dev:menu:*` | dev handlers | Developer-specific tools |
| `minaai:btn:*`, `minaai:menu:*` | minaai handlers | User-facing AI settings and memories |
| `profile:btn:*`, `profile:menu:*` | profile handlers | User profiles |
| `purge:btn:*`, `purge:modal:*` | purge handlers | Multi-step message purge process |
| `roles:btn:*`, `roles:menu:*` | rolesHandler | Role cleanup, creation, and assignment |
| `ticket:btn:*`, `ticket:menu:*` | ticket handlers | Ticket system setup and operations |

This routing is evident in the large `if/else if` blocks that check `interaction.customId.startsWith(...)`. Many handlers are loaded dynamically using `await import(...)` to improve startup time and memory usage.

**Sources:** src/events/interactions/interactionCreate.ts:59-490

## Command Definition Example

The file `src/commands/bot/bot.ts` provides a clear example of how a command with multiple subcommands is defined.

**Sources:** src/commands/bot/bot.ts

### Subcommand Structure

```typescript
const command: CommandData = {
  name: 'bot',
  description: 'bot related commands',
  category: 'INFO',
  botPermissions: ['EmbedLinks'],
  slashCommand: {
    enabled: true,
    options: [
      {
        name: 'invite',
        description: "get bot's invite",
        type: ApplicationCommandOptionType.Subcommand,
      },
      {
        name: 'stats',
        description: 'get bot stats',
        type: ApplicationCommandOptionType.Subcommand,
      },
    ],
  },
  execute: async (interaction) => {
    const subcommand = interaction.options.getSubcommand();
    
    if (subcommand === 'invite') {
      // Handle invite subcommand
    } else if (subcommand === 'stats') {
      // Handle stats subcommand
    }
  }
};
```

## Event Handling

The event system follows a similar file-based pattern. Each event type (e.g., `messageCreate`, `guildMemberAdd`) has its own file in the `src/events/` directory.

### Event File Structure

```typescript
// src/events/message/messageCreate.ts

export default async (client: BotClient, message: Message) => {
  if (message.author.bot) return;
  
  // Event logic here
};
```

### Event Types

**Message Events:**
- `messageCreate` - When a message is sent
- `messageUpdate` - When a message is edited
- `messageDelete` - When a message is deleted

**Interaction Events:**
- `interactionCreate` - Master router for all interactions
- `modalSubmit` - Modal form submissions

**Guild Events:**
- `guildCreate` - Bot joins a server
- `guildDelete` - Bot leaves a server
- `guildMemberAdd` - Member joins
- `guildMemberRemove` - Member leaves

**Voice Events:**
- `voiceStateUpdate` - User voice state changes

### Interaction Create Master Router

The `interactionCreate` event is the master router for all Discord interactions. It handles:

1. **Slash Commands** - Routes to appropriate command handler
2. **Context Menus** - Routes to appropriate context menu handler
3. **Button Clicks** - Routes based on `customId` prefix
4. **Select Menu Changes** - Routes based on `customId` prefix
5. **Modal Submissions** - Routes based on `customId` prefix
6. **Autocomplete** - Routes to command's autocomplete handler

**Sources:** src/events/interactions/interactionCreate.ts:59-490

## Help System Integration

The help command dynamically generates documentation based on loaded commands.

**Sources:** src/commands/utility/help.ts

### Help Command Features

- Lists all commands organized by category
- Shows command descriptions and usage
- Provides subcommand information
- Displays required permissions
- Shows bot permission requirements

### Auto-Generation from CommandData

The help system reads the `CommandData` of all loaded commands to build the help documentation automatically, ensuring it stays in sync with the actual command definitions.

## Module Organization

Commands and events are organized by function:

```
src/
├── commands/
│   ├── admin/          # Admin commands
│   ├── ai/             # AI commands
│   ├── bot/            # Bot info commands
│   ├── dev/            # Developer commands
│   ├── economy/        # Economy commands
│   ├── fun/            # Fun commands
│   ├── moderation/     # Moderation commands
│   ├── music/          # Music commands
│   └── utility/        # Utility commands
├── events/
│   ├── interactions/   # Interaction handlers
│   ├── message/        # Message handlers
│   ├── voice/          # Voice handlers
│   └── guild/          # Guild handlers
└── handlers/
    ├── interactions/   # Component routers
    └── commands/       # Command executors
```

## Error Handling

The command system includes comprehensive error handling:

- **Validation**: Commands validate user input before execution
- **Permission Checks**: Both user and bot permissions are verified
- **Rate Limiting**: Commands respect rate limits
- **User Feedback**: Errors are communicated clearly to users
- **Logging**: All errors are logged for debugging

## Performance Optimizations

- **Lazy Loading**: Heavy handlers are imported only when needed
- **Command Caching**: Slash commands are cached after first load
- **Event Debouncing**: Rapid events are debounced where appropriate
- **Async Processing**: Long-running operations use async patterns

## Source Files Reference

The following files were used as context for generating this page:

- src/events/interactions/interactionCreate.ts
- src/structures/BotClient.ts
- types/commands.d.ts
- src/structures/CommandCategory.ts
- src/commands/bot/bot.ts
- src/commands/utility/help.ts
