# Discord Integration Guide

Automatically send document notifications to Discord channels.

## Setup

### 1. Prepare Discord Server

If you don't have a server:
1. Open Discord
2. Click **+** button on bottom left
3. **Create My Own** → Create server

### 2. Create Webhook

1. Right-click the channel for notifications
2. **Edit Channel** (or ⚙️ icon)
3. Click **Integrations** in left menu
4. **Webhooks** → **New Webhook**
5. Name: `Vibe Coding MCP`
6. Avatar: (optional)
7. **Copy Webhook URL**

### 3. Set Environment Variable (Optional)

```env
DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/xxx/yyy...
```

Or pass it directly when calling.

## Usage

### Ask Claude

```
"Send deployment notification to Discord"
```

### Direct Call

```typescript
// Using environment variable
await publishDocument({
  document: "# Deployment Complete 🚀\n\n- Version: v2.3.0\n- Env: Production",
  title: "Deployment Notification",
  platform: "discord"
});

// Or pass webhook URL directly
await publishDocument({
  document: "# Notification\n\nNew document published.",
  title: "Notification",
  platform: "discord",
  options: {
    webhookUrl: "https://discord.com/api/webhooks/xxx/yyy"
  }
});
```

## Result

- Message sent to specified channel
- Markdown format preserved
- Returns success/failure status

## Discord Message Example

```
🎉 **Vibe Coding MCP Test**

✅ Discord integration works!

• Platform: Discord
• Status: Connected
• Time: 1/15/2024, 3:00:00 PM
```

## Supported Features

| Feature | Support |
|---------|---------|
| Text messages | ✅ |
| Markdown | ✅ |
| Embed messages | ✅ |
| Custom username | ✅ |
| Custom avatar | ✅ |
| Code blocks | ✅ |

## Advanced: Embed Messages

Internally supports embed messages:

```typescript
// Document publish notification (structured embed)
await sendDocumentPublishedNotificationDiscord(
  "API Reference",           // title
  "https://example.com/doc", // URL
  "Notion",                  // platform
  "New API docs published",  // description
  { webhookUrl: "..." }
);
```

Result: Displays as beautiful embed card

## Security

- **SSRF Protection**: Only `discord.com`, `discordapp.com` hosts allowed
- **Timeout**: 30 second limit
- **Retry**: 3 retries with exponential backoff on failure

## Troubleshooting

### "DISCORD_WEBHOOK_URL is not set"
- Set environment variable or pass webhookUrl in options

### "Discord webhook error: 404"
- Check if webhook was not deleted
- Verify URL is correct

### "Invalid webhook URL"
- URL must start with `https://discord.com/api/webhooks/`
- Other domains blocked by SSRF protection

### Message not appearing
- Check webhook permissions in channel
- Verify bot is not blocked in channel
