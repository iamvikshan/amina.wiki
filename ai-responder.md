# Mina AI - The Responder

The Mina AI Responder is a sophisticated, conversational AI system integrated into the Amina bot. It is designed to provide dynamic, context-aware, and personality-driven responses to user messages in Discord. Powered by Google's Generative AI, the system can interact in Direct Messages (DMs), specific "free-will" channels, or when directly mentioned.

The core of the feature is the `AiResponderService`, which manages the entire lifecycle of an AI interaction, from determining if a response is warranted to generating and sending the final message. It leverages a distinct personality defined in a system prompt, maintains conversation history, recalls long-term memories, and can even use tools to perform actions within Discord. The system is highly configurable at both a global (developer) level and a per-guild (admin) level.

**Sources:** src/services/aiResponder.ts, src/events/message/messageCreate.ts, src/data/prompt.md, src/database/schemas/Dev.ts, src/handlers/dev/minaai/handlers.ts, src/handlers/admin/ai/index.ts, src/commands/dev/sub/minaAi.ts

## Architecture Overview

The AI Responder system is triggered by the `messageCreate` event. The `AiResponderService` acts as the central orchestrator, deciding whether to respond and then coordinating with various helpers and services to generate a reply.

### System Flow

1. **Message Event**: Discord's `messageCreate` event is fired
2. **Eligibility Check**: `shouldRespond()` determines if the bot should reply
3. **Context Retrieval**: Loads guild settings, user preferences, and conversation history
4. **Memory Lookup**: Fetches relevant memories from the vector database
5. **Response Generation**: Calls the Gemini API with formatted context
6. **Post-Processing**: Applies personality rules and formatting
7. **Send Message**: Posts the response back to Discord
8. **Memory Update**: Stores the conversation in memory for future context

## Core Logic: AiResponderService

The `AiResponderService` class is the brain of the AI system, containing the primary logic for handling interactions. It is a singleton instance responsible for initialization, eligibility checks, and response generation.

**Sources:** src/services/aiResponder.ts

### Initialization

The service is initialized via the `initialize()` method. This method reads the global AI configuration from the database (via `configCache`) and sets up the `GoogleAiClient` if the AI is globally enabled and a Gemini API key is present. The client is only recreated if its core configuration (model, timeout, API key) changes, optimizing resource usage.

**Sources:** src/services/aiResponder.ts:85-121, src/database/schemas/Dev.ts:40-73

### Eligibility Check: shouldRespond()

Before generating any response, the `shouldRespond()` method performs a series of checks to determine if the bot should reply to a given message. This prevents unwanted responses and respects user/admin configurations.

The logic flow is as follows:

1. **Ignore System Messages**: Ignore messages from other bots, system messages, or webhooks
2. **User Preferences**: Check the user's `ignoreme` preference
3. **Global Toggle**: Check if the AI is globally enabled
4. **Context Determination**: Determine the context (DM or guild channel)
5. **DM Settings**: If in a DM, check if DMs are globally enabled and if the user allows DMs
6. **Guild Settings**: If in a guild, check if the AI is enabled for that specific guild
7. **Circuit Breaker**: Check if the guild is temporarily disabled due to a high failure rate
8. **Response Mode**: Determine the response mode based on guild settings (`freewill` or `mention`)

### Response Generation: generateResponse()

Once eligibility is confirmed, the `generateResponse()` method orchestrates the response creation process:

1. **Load Context**:
   - Fetch recent message history (conversation context)
   - Load guild-specific AI settings
   - Retrieve user preferences

2. **Memory Retrieval**:
   - Query the vector database for relevant memories
   - Score and rank memories by relevance
   - Include high-scoring memories in the system prompt

3. **Build Prompt**:
   - Start with the base system prompt from `src/data/prompt.md`
   - Inject guild and user-specific settings
   - Add recent conversation history
   - Include retrieved memories

4. **Call Gemini API**:
   - Send the complete prompt to Google Generative AI
   - Apply configured model and parameters
   - Respect timeout limits

5. **Post-Process Response**:
   - Apply personality rules (lowercase, single sentence, etc.)
   - Sanitize mentions and sensitive data
   - Trim to Discord message limits
   - Apply formatting rules

6. **Send and Remember**:
   - Post the response to Discord
   - Store the interaction in the memory vector database
   - Log the interaction for analytics

## Mina AI Personality

The AI personality is defined in the system prompt and enforced through post-processing rules. Key personality traits:

| Trait | Description | Example |
|-------|-------------|---------|
| **Sharp & Sassy** | Quick-witted, sometimes sarcastic responses | "yeah right 💀" |
| **Lowercase** | No capital letters, ever | always use lowercase |
| **Single Sentence** | Replies are almost always one sentence | "that's not how it works lol" |
| **Slang** | Uses Gen Z and internet slang naturally | "fr fr", "no cap", "sus" |
| **Cares Secretly** | Shows concern despite the sarcasm | "i mean if you really need help..." |
| **Context Aware** | Remembers previous conversations | References earlier messages |

## Configuration Levels

### Global Configuration (Developer)

Developer-level settings control the overall behavior of the AI system:

- **Enabled**: Whether the AI feature is active globally
- **Model Selection**: Which Gemini model to use
- **Temperature**: Controls response randomness (0-1)
- **Max Tokens**: Maximum response length
- **Timeout**: Maximum wait time for API response

Access: `/dev ai config` or database directly

### Guild Configuration (Admin)

Server admins can customize AI behavior for their server:

- **Enabled**: Enable/disable AI for the server
- **Response Mode**: `freewill` (responds to all) or `mention` (respond only when mentioned)
- **Channel Whitelist**: Specific channels where AI can respond
- **Channel Blacklist**: Channels where AI is forbidden
- **Response Rate**: Probability of responding (0-1)

Access: `/admin ai config` command

### User Preferences

Individual users can opt-out or customize their interactions:

- **ignoreme**: Flag to disable AI responses for the user
- **DM Preference**: Allow or block AI DMs

## Response Modes

### Free-Will Mode

In `freewill` mode, the AI can respond to any message it considers relevant. The system uses heuristics to decide:

- **Keyword Matching**: Respond if message contains certain keywords
- **Context Relevance**: Respond if the message continues an active conversation
- **Random Chance**: Small chance to respond even without keywords
- **Message Length**: Longer messages are more likely to get responses

### Mention Mode

In `mention` mode, the AI only responds when:

- The bot is explicitly mentioned with `@amina`
- The bot is replied to in a message thread
- The bot is tagged in a message

This mode is useful for servers where you want to control AI interactions more strictly.

## Integration with Other Systems

### Memory System

The AI Responder integrates with the memory system to:

- Store conversations for future context
- Retrieve relevant past interactions
- Build long-term understanding of user personalities

Memory is stored in Upstash Vector for semantic similarity search.

### Moderation System

The AI respects moderation settings:

- Won't respond in muted channels
- Checks user permissions before responding
- Can be muted or rate-limited per user

### Error Handling

The system includes circuit breakers:

- If a guild experiences high API failure rates, it's temporarily disabled
- Graceful degradation if the Gemini API is unavailable
- Logging of errors for debugging

## Advanced Features

### Tool Integration

The AI can potentially use tools to perform actions:

- React to messages
- Create threads
- Pin important messages
- Future: Execute moderation actions

### Long-Term Memory

Through the vector database, the AI can:

- Remember user personalities and preferences
- Recall important conversations
- Build context across multiple conversations
- Forget old irrelevant data

### Personality Override

Server admins can customize the personality:

- Add custom system prompts
- Adjust tone and response style
- Configure specific behaviors for their community

## Troubleshooting

### AI Not Responding

1. Check if AI is globally enabled: `/dev ai config`
2. Check if AI is enabled for the guild: `/admin ai config`
3. Verify Gemini API key is set and valid
4. Check if you're in a blacklisted channel
5. Verify you haven't set `ignoreme` flag

### Responses Are Slow

1. Check network connectivity to Gemini API
2. Verify API rate limits haven't been exceeded
3. Check bot's memory usage
4. Reduce `maxTokens` to get faster responses

### Responses Are Off-Topic

1. Check guild-specific prompt configuration
2. Verify memory database is working correctly
3. Check if user has provided conflicting settings

### API Errors

1. Verify Gemini API key is valid
2. Check API quota and billing
3. Review error logs in bot console
4. Contact Google Cloud support if issue persists

## Source Files Reference

The following files were used as context for generating this page:

- src/services/aiResponder.ts
- src/events/message/messageCreate.ts
- src/data/prompt.md
- src/database/schemas/Dev.ts
- src/handlers/dev/minaai/handlers.ts
- src/handlers/admin/ai/index.ts
- src/commands/dev/sub/minaAi.ts
