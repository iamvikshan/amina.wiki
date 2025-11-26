# UI Interaction Handlers

The UI Interaction Handling system is a core component of Amina's architecture, responsible for processing all non-command interactions originating from Discord's UI components, such as buttons, select menus, and modals. This system provides a centralized routing mechanism that directs user actions to the appropriate business logic, enabling complex, multi-step, and interactive features.

The central entry point for this system is the `interactionCreate` event listener. It acts as a primary router, inspecting the `customId` of each incoming interaction to delegate it to a specific handler module. This modular approach keeps the interaction logic organized by feature (e.g., `profile`, `roles`, `admin`) and allows for the creation of sophisticated, stateful user workflows.

**Sources:** src/events/interactions/interactionCreate.ts, src/helpers/componentHelper.ts, src/structures/VirtualInteraction.ts, src/handlers/dev/main-hub.ts, src/handlers/roles/add-to-user/index.ts, src/handlers/minaai/memories.ts, src/commands/utility/profile.ts, types/handlers.d.ts, src/handlers/dev/minaai/handlers.ts

## Architecture Overview

The interaction handling architecture is built around a `customId`-based routing system within the `interactionCreate.ts` event handler. When a user interacts with a UI component, Discord sends an interaction object with a unique `customId`. The system parses this ID to determine the feature module and specific handler to invoke.

**Sources:** src/events/interactions/interactionCreate.ts

### Routing Strategy

The `customId` follows a pattern of prefixes separated by colons:

```
<feature>:<type>:<action|data>
```

**Examples:**
- `profile:btn:view` - Profile button to view profile
- `roles:user:select` - Roles component for user selection
- `dev:menu:category` - Developer menu for category selection
- `minaai:btn:view_memories` - Mina AI button to view memories
- `admin:btn:purge` - Admin button to start purge

### Handler Modules

Handlers are organized by feature in the `src/handlers/` directory:

| Feature | Location | Purpose |
|---------|----------|---------|
| **Admin** | `admin/` | Server administration and moderation |
| **Roles** | `roles/` | Role management and assignment |
| **Developer** | `dev/` | Developer-only tools and utilities |
| **Mina AI** | `minaai/` | User-facing AI features and settings |
| **Profile** | `profile/` | User profile viewing and editing |
| **Purge** | `purge/` | Multi-step message purging workflow |
| **Ticket** | `ticket/` | Ticket system operations |

### Master Router Flow

The `interactionCreate` handler follows this flow:

1. **Event received** - Discord sends interaction object
2. **Parse customId** - Extract feature and action from `customId`
3. **Route to handler** - Load appropriate handler module based on prefix
4. **Execute logic** - Handler processes the interaction and updates UI/state
5. **Send response** - Send message update, modal, or reply to user

## Component Helper Utilities

The `componentHelper` module provides utility functions for creating and managing interactive components.

**Sources:** src/helpers/componentHelper.ts

### Key Functions

**createButton(customId, label, style)**
- Creates a button component with a specified `customId`
- Supports different styles (Primary, Secondary, Danger, etc.)

**createSelectMenu(customId, options)**
- Creates a select menu with default or custom options
- Supports single and multi-select modes

**updateComponentData(interaction, newCustomId)**
- Updates a component's `customId` with new data
- Used for multi-step workflows where state changes between steps

**parseCustomId(customId)**
- Parses a `customId` string into components
- Returns `{feature, type, action, data}`

## VirtualInteraction Structure

The system uses a `VirtualInteraction` structure to represent interactions in a standardized way.

**Sources:** src/structures/VirtualInteraction.ts

### VirtualInteraction Properties

```typescript
interface VirtualInteraction {
  userId: string              // Discord user ID
  guildId: string            // Discord guild ID
  channelId: string          // Discord channel ID
  customId: string           // Component's customId
  interactionType: string    // "button" | "select" | "modal"
  values?: string[]          // Selected values from select menu
  modalFields?: object       // Form fields from modal
  metadata?: {
    feature: string          // Handler feature name
    action: string           // Handler action name
    parsedData: object       // Decoded data from customId
  }
}
```

## Example Workflows

### Role Assignment Multi-Step Workflow

A complex workflow demonstrating the UI interaction system:

1. **User runs command** - `/role assign`
2. **First UI** - UserSelectMenu displayed (`customId: roles:user:select`)
3. **User selects members** - Handler receives interaction
4. **Second UI** - RoleSelectMenu displayed with encoded user IDs
5. **User selects roles** - Handler decodes user IDs, fetches roles
6. **Third UI** - Confirmation buttons displayed (`customId: roles:btn:assign_confirm`)
7. **User confirms** - Handler assigns roles to members
8. **Final response** - Success/failure message sent

### Developer Hub Navigation

Demonstrates hierarchical UI navigation:

1. `/dev hub` command opens StringSelectMenu with categories
2. `customId: dev:menu:category`
3. Selecting "mina ai" calls `showMinaaiMenu`
4. New StringSelectMenu displayed with mina AI options
5. Each option routes to appropriate developer handler

## Handler Implementation Pattern

Standard pattern for implementing an interaction handler:

```typescript
// src/handlers/feature/action.ts

import { VirtualInteraction } from '@/structures/VirtualInteraction';

export async function handleFeatureAction(
  interaction: VirtualInteraction,
  client: BotClient
) {
  try {
    // 1. Extract necessary data from interaction
    const { userId, guildId, values } = interaction;
    const customData = interaction.metadata.parsedData;

    // 2. Perform business logic
    const result = await businessLogic(userId, customData);

    // 3. Update UI or send response
    if (result.success) {
      await interaction.reply({
        content: 'Operation successful!',
        ephemeral: true
      });
    } else {
      await interaction.reply({
        content: `Operation failed: ${result.error}`,
        ephemeral: true
      });
    }

    // 4. Log interaction for audit trail
    client.logger.info(`Feature action executed by ${userId}`);

  } catch (error) {
    client.logger.error(`Error in handleFeatureAction: ${error}`);
    await interaction.reply({
      content: 'An error occurred. Please try again.',
      ephemeral: true
    });
  }
}
```

## State Management in Workflows

For multi-step workflows, state is encoded in the `customId`:

**Encoding Data**
- Complex data is Base64-encoded into `customId`
- Reduces payload size and keeps state client-side
- Example: User IDs, selections, form data

**Decoding Data**
- When handler receives interaction, it decodes the `customId`
- Reconstructs previous state from encoded data
- Validates state hasn't been tampered with (optional checksum)

## Error Handling

The system includes comprehensive error handling:

- **Validation** - Verify user permissions before executing handler
- **Try-Catch** - All handlers wrapped in error handling
- **User Feedback** - Errors communicated clearly to user
- **Logging** - All interactions logged for debugging
- **Rate Limiting** - Prevent abuse through interaction rate limiting

## Performance Optimizations

- **Lazy Loading** - Handler modules loaded only when needed
- **Async Processing** - Heavy operations don't block other interactions
- **Caching** - Frequently accessed data cached (roles, users, etc.)
- **Debouncing** - Rapid interactions debounced to prevent spam

## Security Considerations

- **Permission Checks** - Verify user has permission for action
- **Guild Isolation** - Operations scoped to specific guild
- **Data Validation** - All user input validated before processing
- **Interaction Expiry** - Interactions expire after Discord's timeout
- **Checksum Validation** - Optional checksums in encoded `customId` prevent tampering

## Debugging UI Interactions

### Monitoring Interactions

Enable detailed logging to see interaction flow:

```typescript
// Set LOG_LEVEL=DEBUG in .env
client.logger.debug(`Interaction received: ${customId}`);
client.logger.debug(`Parsed as: feature=${feature}, action=${action}`);
```

### Common Issues

**"customId not found"**
- Verify handler module exists for the feature
- Check `customId` format matches expected pattern

**"Interaction failed"**
- Check user permissions
- Verify all required data is present in `customId`
- Check interaction hasn't expired (3 seconds for buttons)

**"Component disabled"**
- Interaction already processed
- Component timeout (15 minutes for most components)
- User no longer has permission

## Source Files Reference

The following files were used as context for generating this page:

- src/events/interactions/interactionCreate.ts
- src/helpers/componentHelper.ts
- src/structures/VirtualInteraction.ts
- src/handlers/dev/main-hub.ts
- src/handlers/roles/add-to-user/index.ts
- src/handlers/minaai/memories.ts
- src/commands/utility/profile.ts
- types/handlers.d.ts
- src/handlers/dev/minaai/handlers.ts
