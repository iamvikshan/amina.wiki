# Database Schema

The Amina bot utilizes MongoDB as its primary data store, with Mongoose serving as the Object Data Modeling (ODM) library to manage relationships between data, provide schema validation, and translate between objects in code and their representation in MongoDB. The database is responsible for persisting all guild-specific configurations, global user data, AI memories, moderation logs, and other feature-specific information.

The database connection is established at startup via the `initializeMongoose` function, which connects to the MongoDB instance specified in the environment configuration. This centralizes data management and ensures consistent data access patterns across the application. The system is designed around several core collections, each with a defined schema to maintain data integrity.

**Sources:** src/database/mongoose.ts, types/schemas.d.ts, src/database/schemas/AiMemory.ts, src/database/schemas/ModLog.ts, src/database/schemas/Dev.ts, src/database/schemas/Suggestions.ts, src/database/schemas/TruthOrDare.ts, src/services/memoryService.ts

## Database Initialization

The connection to MongoDB is handled by the `initializeMongoose` function. This asynchronous function attempts to connect to the database using the `MONGO_CONNECTION` string from the application's secrets. If the connection is successful, a success message is logged; otherwise, the process exits with an error, preventing the bot from running without a database.

**Sources:** src/database/mongoose.ts:7-20

The initialization ensures proper connection pooling and error handling at startup. All subsequent queries use this established connection through Mongoose models.

## Entity Relationship Overview

The Amina database consists of several interconnected collections:

- **Guild** - Per-server configurations and settings
- **User** - Global user preferences and data
- **AI Memory** - Long-term conversational memories
- **Mod Log** - Moderation action audit trail
- **Dev Config** - Global bot configuration (singleton)
- **Suggestions** - User-submitted suggestions
- **Truth or Dare** - Game data

Relationships flow from Guild and User entities down to their associated memories and logs, with Dev Config serving as a centralized configuration store.

## Core Schemas

### Guild Schema

The **Guild** schema (represented by the `IGuildSettings` interface) stores all settings and configurations specific to a Discord server (guild). This is the most complex schema, containing nested objects for various bot features. The `_id` of a document in this collection corresponds to the Discord Guild ID.

**Sources:** types/schemas.d.ts:6-105

| Field | Type | Description |
|-------|------|-------------|
| _id | string | The Discord Guild ID |
| server | object | Core server information: name, region, owner, setup status |
| stats | object | XP system configuration |
| ticket | object | Ticket system settings: log channel, limits, topics |
| automod | object | Automoderation rules: anti-spam, anti-links, strike limits |
| invite | object | Invite tracking and rank settings |
| logs_channel | string | General logging channel ID |
| logs | object | Granular logging toggles for events |
| moderation | object | Moderation settings: staff roles, mute role |
| warn | object | Warning system thresholds and actions |

### User Schema

The **User** schema stores global user preferences and state that persists across guilds. This allows personalized features like the `ignoreme` flag (opt-out from AI responses) to work globally.

**Key Fields:**
- `_id` - Discord User ID
- `ignoreme` - Boolean flag to opt-out of AI responses
- `profile` - User profile information
- `settings` - Global user preferences

### AI Memory Schema

The **AiMemory** schema stores long-term conversation memories extracted from interactions. Memories are tagged with context about when and where they occurred.

**Sources:** src/database/schemas/AiMemory.ts

**Key Fields:**
- `_id` - Unique memory ID
- `userId` - Discord user ID
- `guildId` - Discord guild ID
- `content` - The memory text
- `embedding` - Vector embedding (for semantic search)
- `timestamp` - When memory was created
- `context` - Metadata about the conversation

**Memory Storage:**
- Text is stored in MongoDB
- Vector embeddings are stored in Upstash Vector DB
- Retrieval uses semantic similarity matching
- Memories automatically expire after configured TTL

### Moderation Log Schema

The **ModLog** schema records all moderation actions taken within a guild, creating an audit trail for staff.

**Sources:** src/database/schemas/ModLog.ts

**Key Fields:**
- `_id` - Unique log entry ID
- `guildId` - Discord guild ID
- `userId` - User who was moderated
- `moderatorId` - Staff member who took action
- `action` - Type of action (warn, mute, kick, ban, etc.)
- `reason` - Explanation for the action
- `timestamp` - When action occurred
- `duration` - Length of temporary actions (mutes, bans)
- `resolved` - Whether temporary action has been lifted

**Action Types:**
- **warn** - Warning issued
- **mute** - User muted in guild
- **unmute** - Mute removed
- **kick** - User removed from guild
- **ban** - User banned from guild
- **unban** - Ban removed
- **strike** - Automatic strike from automod

### Developer Config Schema

The **Dev** schema is a singleton collection containing global bot configuration that can be modified at runtime without restarting.

**Sources:** src/database/schemas/Dev.ts

**Key Fields:**
- `_id` - Always "dev-config" (singleton)
- `presence` - Bot status/activity
- `ai` - Global AI settings (model, token limits)
- `features` - Feature flags
- `stats` - Cached bot statistics

**Modifications:**
- Updated via `/dev config` command
- Changes applied immediately
- Persists across bot restarts

### Additional Schemas

**Suggestions Schema** (src/database/schemas/Suggestions.ts)
- Stores user-submitted feature suggestions
- Fields: guildId, userId, suggestion, timestamp, status

**Truth or Dare Schema** (src/database/schemas/TruthOrDare.ts)
- Stores custom truth/dare prompts per guild
- Fields: guildId, prompts, categories, timestamp

## Data Access Patterns

### Query Examples

**Get guild settings:**
```typescript
const guild = await Guild.findById(guildId);
```

**Get user preferences:**
```typescript
const user = await User.findById(userId);
```

**Retrieve recent memories:**
```typescript
const memories = await AiMemory.find({ userId })
  .sort({ timestamp: -1 })
  .limit(20);
```

**Get moderation history:**
```typescript
const logs = await ModLog.find({ 
  guildId,
  userId 
}).sort({ timestamp: -1 });
```

## Performance Optimizations

### Indexing Strategy

- `_id` fields are automatically indexed
- `guildId` and `userId` fields have composite indexes for common queries
- `timestamp` fields indexed for time-based sorting
- Compound indexes on frequently used query combinations

### Data Caching

- Guild settings cached after first access
- User preferences cached per session
- Dev config cached globally
- Cache invalidated on updates

### Query Optimization

- Projection used to fetch only needed fields
- Batch operations for bulk updates
- Connection pooling managed by Mongoose
- TTL indexes for automatic memory expiration

## Schema Validation

All schemas include:

- **Type checking** - Mongoose ensures correct field types
- **Default values** - Sensible defaults for optional fields
- **Custom validators** - Business logic validation
- **Immutable fields** - Protection against accidental changes
- **Timestamps** - Automatic `createdAt` and `updatedAt`

## Migrations and Schema Updates

When schema changes are needed:

1. Add new fields with defaults
2. Lazy migrate existing documents on access
3. Run migration scripts for large changes
4. Test thoroughly on staging database first
5. Deploy with backward compatibility

## Backup and Recovery

Production database should include:

- Automated daily backups
- Point-in-time recovery capability
- Replication for high availability
- Regular backup verification
- Disaster recovery procedures

## Source Files Reference

The following files were used as context for generating this page:

- src/database/mongoose.ts
- types/schemas.d.ts
- src/database/schemas/AiMemory.ts
- src/database/schemas/ModLog.ts
- src/database/schemas/Dev.ts
- src/database/schemas/Suggestions.ts
- src/database/schemas/TruthOrDare.ts
- src/services/memoryService.ts
