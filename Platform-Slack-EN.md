# Slack Integration Guide

Automatically send document notifications to Slack channels.

## Setup

### 1. Create Slack App

1. Go to [Slack API](https://api.slack.com/apps)
2. Click **Create New App**
3. Select **From scratch**
4. App Name: `Vibe Coding MCP`
5. Select Workspace, then **Create App**

### 2. Enable Incoming Webhooks

1. Click **Incoming Webhooks** in left menu
2. **Activate Incoming Webhooks** → **On**
3. Click **Add New Webhook to Workspace**
4. Select channel, then **Allow**
5. Copy **Webhook URL**

### 3. Set Environment Variable (Optional)

```env
SLACK_WEBHOOK_URL=https://hooks.slack.com/services/T.../B.../xxx...
```

Or pass it directly when calling.

## Usage

### Ask Claude

```
"Summarize today's work and notify Slack"
```

### Direct Call

```typescript
// Using environment variable
await publishDocument({
  document: "# Work Summary\n\n- Feature A done\n- Bug B fixed",
  title: "Work Summary",
  platform: "slack"
});

// Or pass webhook URL directly
await publishDocument({
  document: "# Notification\n\nNew document published.",
  title: "Notification",
  platform: "slack",
  options: {
    webhookUrl: "https://hooks.slack.com/services/T.../B.../xxx"
  }
});
```

## Result

- Message sent to specified channel
- Markdown converted to Slack mrkdwn format
- Returns success/failure status

## Slack Message Format

Input:
```markdown
## Title
**Bold** text and `code`

- Item 1
- Item 2
```

Output (Slack mrkdwn):
```
*Title*
*Bold* text and `code`

• Item 1
• Item 2
```

## Supported Features

| Feature | Support |
|---------|---------|
| Text messages | ✅ |
| Markdown conversion | ✅ |
| Code blocks | ✅ |
| Links | ✅ |
| Custom channel | ✅ |
| Custom username | ✅ |
| Emoji icon | ✅ |

## Security

- **SSRF Protection**: Only `hooks.slack.com` host allowed
- **Timeout**: 30 second limit
- **Retry**: 3 retries with exponential backoff on failure

## Troubleshooting

### "SLACK_WEBHOOK_URL is not set"
- Set environment variable or pass webhookUrl in options

### "Slack webhook error: 404"
- Verify Webhook URL is correct
- Check if Slack App was not deleted

### "Invalid webhook URL"
- URL must start with `https://hooks.slack.com/services/`
- Other domains blocked by SSRF protection
