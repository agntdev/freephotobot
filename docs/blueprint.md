# FreePhotoBot — Bot specification

**Archetype:** custom

**Voice:** friendly and helpful — write every user-facing message, button label, error, and empty state in this voice.

FreePhotoBot is a Telegram bot that allows users to generate AI images instantly by sending free-text prompts, with no cost or signup required. It provides a simple, low-friction experience for public users to create and receive photorealistic images directly in chat.

> This is the complete contract for the bot. Implement EVERY entry point, flow, feature, integration, and edge case below. The completeness review checks the bot against this document after each build pass.

## Primary audience

- General public
- Telegram users
- AI image enthusiasts

## Success criteria

- Users can generate images instantly with free-text prompts
- Rate-limiting prevents abuse while maintaining accessibility
- Retry functionality allows users to refine results
- Error handling provides clear feedback without disrupting flow

## Entry points

Every feature must be reachable from the bot's command/button surface (button-first; only /start and /help are slash commands).

- **/start** (command, actor: user, command: /start) — Open the main menu and show welcome message
- **/help** (command, actor: user, command: /help) — Show usage instructions and example prompts
- **Retry** (button, actor: user, callback: retry:prompt) — Regenerate image using the same prompt
- **New** (button, actor: user, callback: new:prompt) — Clear current prompt and start fresh

## Flows

### Image Generation
_Trigger:_ User sends text message

1. Receive text prompt
2. Show typing indicator
3. Generate image
4. Send image with prompt caption
5. Add Retry/New buttons

_Data touched:_ Prompt, Generated Image

### Rate Limit Handling
_Trigger:_ User exceeds rate limit

1. Detect rate limit violation
2. Show polite rate-limit message
3. Notify admin of potential abuse

_Data touched:_ Rate/usage record

### Error Handling
_Trigger:_ Image generation fails

1. Detect generation failure
2. Show error message
3. Suggest simpler prompt
4. Notify admin of error

### Retry Flow
_Trigger:_ User clicks Retry button

1. Retrieve last prompt
2. Regenerate image
3. Send new image with same prompt
4. Update rate limit counter

_Data touched:_ Prompt, Generated Image, Rate/usage record

## Data entities

Durable data (must survive a restart) uses the toolkit's persistent store, never in-memory maps.

- **User** _(retention: persistent)_ — Telegram account interacting with the bot
  - fields: Telegram user ID, Last request timestamp, Request count (minute/day)
- **Prompt** _(retention: persistent)_ — User-provided text description for image generation
  - fields: Text content, Timestamp, User ID
- **Generated Image** _(retention: persistent)_ — AI-generated image produced in response to a prompt
  - fields: Image file ID, Prompt text, Timestamp, User ID
- **Rate/Usage Record** _(retention: persistent)_ — Per-user request tracking for abuse control
  - fields: Request count (minute), Request count (day), Last request timestamp

## Integrations

- **Telegram** (required) — Bot API messaging
- **Image Generation API** (required) — AI image generation
- **Admin Notifications** (required) — Error and abuse monitoring
Call external APIs against their real contract (correct endpoints, ids, params); credentials from env. Do not fake responses.

## Owner controls

- Configure rate limits (5/minute, 100/day)
- Set admin notification Telegram ID
- Adjust prompt moderation rules
- Change image quality/compression settings

## Notifications

- Admin receives error notifications for failed generations
- Admin receives abuse warnings for rate limit violations
- Users receive rate-limit feedback messages

## Permissions & privacy

- Only store minimal user data (ID and request timestamps)
- Images are only shared with requesting users
- Prompt content is not stored beyond moderation needs
- No user accounts or personal data collected

## Edge cases

- Prompt contains disallowed content (blocked with polite message)
- User sends multiple requests simultaneously (rate-limited)
- Image generation API returns invalid output (error handled gracefully)
- User repeatedly clicks Retry (still counted against rate limits)

## Required tests

- Verify image generation from text prompts
- Test rate-limiting behavior at thresholds
- Validate error handling for failed generations
- Confirm retry functionality with same prompt
- Test admin notification flow for errors and abuse

## Assumptions

- Image generation API is available and reliable
- Moderation rules are sufficient to block disallowed content
- Rate limits are appropriate for resource constraints
- Users understand this is a free, no-strings-attached service
