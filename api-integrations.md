# External API Integrations

Amina leverages a variety of external APIs to provide its rich feature set, ranging from AI-powered conversations to utility commands and error reporting. These integrations are essential for functionalities like AI responses, fetching changelogs, providing user-specific context, and sending reports. Configuration for these services is managed through environment variables, which are defined in the project's type definitions.

The core of these integrations involves making HTTP requests to third-party services. Each integration is designed with error handling and rate limiting in mind to ensure reliability.

**Sources:** src/helpers/googleAiClient.ts, src/commands/bot/bot.ts, src/events/message/messageCreate.ts, src/handlers/report.ts, package.json, src/services/aiResponder.ts, app.json, types/config.d.ts

## Google AI API

The Google AI API powers the bot's AI responder system through the Gemini model. It enables natural language understanding and generation.

**Sources:** src/helpers/googleAiClient.ts:14-20, src/services/aiResponder.ts:19

### Configuration

| Key | Description | Optional | Source |
|-----|-------------|----------|--------|
| `GOOGLE_AI_KEY` | API key for authenticating with Google's Generative AI service | ❌ Required | types/config.d.ts:35 |
| `GOOGLE_AI_MODEL` | The model identifier (e.g., `gemini-2.0-flash`) | ❌ Required | types/config.d.ts:36 |

### AI Response Flow

When a user message triggers the AI responder, a sequence of actions is initiated to generate and deliver a response. This includes:

1. Fetching AI configuration for the guild
2. Building context with user memories and conversation history
3. Calling the GoogleAiClient with the constructed prompt
4. Formatting and sending the response

**Sources:** src/events/message/messageCreate.ts:191-195, src/services/aiResponder.ts:200-488

### Request Structure

```typescript
const response = await client.generateContent({
  model: 'gemini-2.0-flash',
  prompt: constructedPrompt,
  systemInstruction: personality,
  temperature: configuredTemperature,
  maxTokens: configuredMaxTokens
});
```

### Error Handling

- Rate limiting detection and backoff
- Token limit exceeded handling
- Invalid API key detection
- Network timeout management

## GitHub API

The GitHub API is used to fetch README, changelog, and repository information for the `/bot info` command.

**Sources:** src/commands/bot/bot.ts:182-236

### Configuration

| Key | Description | Optional | Source |
|-----|-------------|----------|--------|
| `GH_TOKEN` | Personal access token for GitHub API | ✅ Optional | types/config.d.ts:110, app.json:68-72 |
| `repository.url` | Repository URL from package.json | ❌ Required | package.json:19-22 |

### Changelog Retrieval

The system parses the repository URL to extract owner and repo name, then fetches the CHANGELOG.md file:

```typescript
const octokit = new Octokit({ auth: GH_TOKEN });
const response = await octokit.repos.getContent({
  owner: 'iamvikshan',
  repo: 'amina',
  path: 'CHANGELOG.md'
});
```

### Changelog Processing

1. Fetches base64-encoded file content
2. Decodes and parses the changelog
3. Extracts recent updates
4. Formats as Discord embed
5. Sends to user

**Sources:** src/commands/bot/bot.ts:182-236

## Discord Webhooks

Discord Webhooks are used for sending reports and feedback from users to a designated channel for review by developers.

### Report Submission Flow

When a user submits a report via the report modal:

1. Gathers user information and report details
2. Formats data into an embed
3. Sends to pre-configured webhook URL
4. Confirms receipt to user

**Sources:** src/handlers/report.ts

### Configuration

Webhooks are configured through environment variables and stored securely. The webhook client handles authentication automatically.

## Jisho (Japanese Dictionary) API

Provides Japanese word definitions and romaji information when users query Japanese terms.

### Features

- Word lookup by kanji or kana
- Romaji transliteration
- English definitions
- Example sentences

### Rate Limiting

- Public API with rate limits
- Implements exponential backoff
- Caches common queries

## Pronouns.cc API

Provides pronoun information for users to customize their profiles and display preferences in AFK messages.

**Sources:** src/events/message/messageCreate.ts:13-46, src/events/message/messageCreate.ts:223-231

### AFK Message Flow

When a user is mentioned while AFK:

1. System queries pronouns.cc API
2. Retrieves user's preferred pronouns
3. Formats AFK message with pronoun context
4. Sends customized response

### API Integration

```typescript
const response = await fetch('https://pronouns.cc/api/v2/lookup?ids=user_id');
const pronounData = await response.json();
```

## Upstash Vector Database

Stores and retrieves vector embeddings for AI memory and semantic search capabilities.

### Memory Operations

- **Store**: Converts memory text to embeddings, stores in Upstash
- **Retrieve**: Finds semantically similar memories for context
- **Update**: Maintains embeddings as memories are added
- **Delete**: Removes outdated or irrelevant memories

### Performance

- Low-latency vector similarity search
- Supports semantic search across memories
- Automatic TTL-based cleanup

## External Service Best Practices

### Error Handling

All external API calls include:
- Try-catch blocks
- Specific error type detection
- User-friendly error messages
- Automatic retry logic with backoff

### Rate Limiting

- Respect API rate limits
- Implement exponential backoff
- Cache responses when possible
- Queue requests if necessary

### Timeout Management

- Set reasonable timeouts (typically 5-10 seconds)
- Handle timeouts gracefully
- Notify users of issues
- Log failures for debugging

### API Key Security

- Store in environment variables
- Never commit to repository
- Rotate keys regularly
- Use least-privilege access levels

## Monitoring External APIs

### Health Checks

- Periodic validation of API connectivity
- Monitor response times
- Track error rates
- Alert on failures

### Logging

- Log all external API calls
- Record response times
- Track error messages
- Maintain audit trail

### Fallback Strategies

- Cached responses when API is unavailable
- Graceful degradation
- User notifications
- Error recovery procedures

## Adding New API Integrations

To add a new external API:

1. **Create client wrapper** in `src/helpers/`
2. **Add configuration** to `types/config.d.ts`
3. **Implement error handling**
4. **Add logging**
5. **Test thoroughly** including error scenarios
6. **Document** the integration
7. **Add to this page**

## Rate Limits and Quotas

Each external API has different rate limits:

| Service | Tier | Limit | Window |
|---------|------|-------|--------|
| Google AI | Free | Variable | Per minute |
| GitHub API | Authenticated | 5,000 | Per hour |
| Pronouns.cc | Public | Generous | Per IP |
| Jisho | Public | Generous | Per IP |

Monitor usage and adjust caching/batching strategies accordingly.

## Source Files Reference

The following files were used as context for generating this page:

- src/helpers/googleAiClient.ts
- src/commands/bot/bot.ts
- src/events/message/messageCreate.ts
- src/handlers/report.ts
- package.json
- src/services/aiResponder.ts
- app.json
- types/config.d.ts
