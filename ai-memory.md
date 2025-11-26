# Mina AI - Memory System

The Mina AI Memory System provides the AI with long-term conversational memory, enabling it to recall user preferences, facts, and past interactions to create a more personalized and context-aware experience. The system is designed to automatically extract salient information from conversations, store it efficiently, and retrieve it semantically when relevant to a new conversation.

This system utilizes a hybrid storage approach: metadata and conversational context are stored in a MongoDB collection, while semantic vectors for fast retrieval are stored in an Upstash Vector database. User-facing commands allow for viewing and deleting personal memories, ensuring user privacy and control.

**Sources:** src/services/memoryService.ts, src/database/schemas/AiMemory.ts, src/handlers/minaai/memories.ts, src/services/aiResponder.ts, src/handlers/minaai/forget-me.ts, src/commands/dev/sub/minaAi.ts, src/handlers/dev/minaai/handlers.ts, src/handlers/minaai/main-hub.ts

## Architecture Overview

The memory system is primarily driven by the `MemoryService`, which orchestrates the extraction, storage, and recall processes. It integrates with the `AiResponderService` to analyze conversations and inject recalled memories back into the AI's prompt context.

**Sources:** src/services/aiResponder.ts:413-421, src/services/memoryService.ts

The flow is as follows:

1. **Conversation Capture**: After the AI responds to a message, the interaction is passed to `MemoryService`
2. **Memory Extraction**: The service analyzes the message and response to identify salient information
3. **Vector Embedding**: Extracted memories are converted into semantic vectors
4. **Storage**: Both metadata and vectors are stored in MongoDB and Upstash Vector
5. **Retrieval**: When a new message arrives, relevant memories are queried from the vector database
6. **Injection**: Retrieved memories are provided to the AI to influence its responses

## Memory Storage

The system uses two data stores: MongoDB for persistent metadata and Upstash Vector for semantic search.

### MongoDB Schema (ai_memory)

All memory metadata is stored in the `ai-memory` collection in MongoDB. This schema defines the structure of a single memory entry.

**Sources:** src/database/schemas/AiMemory.ts:5-24

| Field | Type | Description |
|-------|------|-------------|
| **_id** | ObjectId | Unique identifier for the memory |
| **userId** | String | Discord user ID who the memory belongs to |
| **guildId** | String | Guild ID where the memory was created (null for DMs) |
| **content** | String | The actual memory content/fact |
| **source** | String | Where the memory came from (e.g., "conversation", "user_provided") |
| **relevanceScore** | Number | How relevant this memory is (0-1) |
| **vectorId** | String | Reference to the vector in Upstash |
| **createdAt** | Date | When the memory was created |
| **lastAccessed** | Date | When the memory was last retrieved and used |
| **accessCount** | Number | How many times this memory has been used |
| **context** | String | Additional context about when/why the memory was created |

### Upstash Vector Database

Upstash Vector stores semantic embeddings of memories for fast similarity search. When the AI receives a message, relevant memories are retrieved using cosine similarity on vectors.

## Memory Lifecycle

### Memory Creation

When the AI responds to a message, the `MemoryService` automatically analyzes the conversation to extract memorable facts.

**Extraction Logic:**
- Identify user preferences mentioned ("I like pizza", "I prefer Python")
- Capture personal facts ("I'm studying at KU", "I work as a developer")
- Remember relationship dynamics ("We had a disagreement about X")
- Note conversation topics and interests

### Memory Retrieval

When a new message arrives, `MemoryService` queries Upstash Vector for semantically similar memories.

**Retrieval Process:**
1. Convert the new message to a vector
2. Search for top-K most similar memories (configurable, default 5)
3. Filter by relevance score threshold
4. Rank by recency and access frequency
5. Return top memories to be injected into the AI's prompt

### Memory Decay

Memories don't decay automatically, but the system prioritizes recently accessed memories. This creates a natural "recency bias" where:
- Frequently used memories stay relevant
- Rarely accessed memories fade into the background
- But old memories can resurface if similar conversations occur

### Memory Deletion

Users can explicitly delete their memories using `/forget-me` or related commands.

**Sources:** src/handlers/minaai/forget-me.ts

Users can:
- Delete a specific memory
- Delete all memories
- Delete memories from a specific guild

## User-Facing Commands

### Memory Management Commands

Users can manage their AI memories through Discord commands:

```
/forget-me list
# Shows all memories about you

/forget-me delete [memory_id]
# Delete a specific memory

/forget-me purge
# Delete ALL your memories (irreversible!)

/minaai memories view
# View your memories with context
```

**Sources:** src/handlers/minaai/memories.ts, src/handlers/minaai/forget-me.ts

### Developer Commands

Developers can manage memory system settings:

```
/dev mina-ai memories stats
# Show memory statistics (total memories, active users, etc.)

/dev mina-ai memories purge-old
# Delete memories older than X days

/dev mina-ai memories vacuum
# Optimize database and remove orphaned memories
```

**Sources:** src/handlers/dev/minaai/handlers.ts, src/commands/dev/sub/minaAi.ts

## Privacy and Control

### User Privacy

- Users own their memories and can delete them anytime
- Memories are isolated per-user
- No memory sharing between users
- Guild-specific memories stay within the guild

### Data Retention

- Memories are retained indefinitely unless explicitly deleted
- Delete requests are permanent and cannot be recovered
- Access logs are maintained for debugging purposes only

### Memory Boundaries

- Memories don't cross server boundaries (guild-specific)
- DM memories are separate from server memories
- Each user has an isolated memory namespace

## Technical Implementation

### MemoryService

The core service that manages all memory operations.

**Key Methods:**
- `createMemory()` - Extract and store new memories from conversations
- `retrieveMemories()` - Query semantically similar memories
- `updateMemoryMetadata()` - Update access counts and timestamps
- `deleteMemory()` - Permanently remove a memory
- `purgeUserMemories()` - Delete all memories for a user

**Sources:** src/services/memoryService.ts

### Integration with AiResponder

The memory system integrates seamlessly with the AI responder:

```
Before AI generation:
1. User sends message
2. System retrieves relevant memories
3. Memories are added to system prompt

After AI generation:
4. The conversation is analyzed for new memories
5. Extracted memories are stored
6. Metadata is updated
```

**Sources:** src/services/aiResponder.ts:413-421

## Troubleshooting

### Memories Not Being Recalled

1. Check if AI memory is globally enabled
2. Verify the Upstash Vector API is accessible
3. Check if memories exist for the user: `/forget-me list`
4. Ensure relevance scores are above threshold

### Irrelevant Memories Being Injected

1. Lower the maximum number of memories injected (default 5)
2. Increase the relevance score threshold
3. Manually delete old or irrelevant memories
4. Reset memories: `/forget-me purge`

### Memory Storage Issues

1. Check MongoDB connection and quota
2. Verify Upstash Vector quota isn't exceeded
3. Check memory database logs: `/dev mina-ai memories stats`
4. Run maintenance: `/dev mina-ai memories vacuum`

## Configuration

### Memory Settings (in dev-config)

| Setting | Default | Description |
|---------|---------|-------------|
| **maxMemoriesPerUser** | 1000 | Maximum memories a user can have |
| **maxMemoriesInjected** | 5 | Maximum memories injected per response |
| **memoryMinRelevance** | 0.5 | Minimum relevance score to include (0-1) |
| **memoryRetention** | -1 | Days to keep memories (-1 = unlimited) |
| **memoryExtractionEnabled** | true | Whether to auto-extract memories |

## Future Enhancements

Potential improvements to the memory system:

- **Temporal Context**: Understand "yesterday", "last week", time-relative memories
- **Memory Relationships**: Link related memories together
- **Memory Decay**: Gradually fade old memories
- **Memory Tagging**: User-defined tags for organization
- **Memory Sharing**: Controlled memory sharing between users
- **Hierarchy**: Organize memories in categories

## Source Files Reference

The following files were used as context for generating this page:

- src/services/memoryService.ts
- src/database/schemas/AiMemory.ts
- src/handlers/minaai/memories.ts
- src/services/aiResponder.ts
- src/handlers/minaai/forget-me.ts
- src/commands/dev/sub/minaAi.ts
- src/handlers/dev/minaai/handlers.ts
- src/handlers/minaai/main-hub.ts
