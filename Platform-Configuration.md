# Platform Configuration

Configure external platforms for document publishing.

## Notion

### Setup

1. Create a Notion integration at [Notion Developers](https://www.notion.so/my-integrations)
2. Copy the API key
3. Create a database and share it with your integration
4. Copy the database ID from the URL

### Environment Variables

```env
NOTION_API_KEY=secret_xxxxxxxxxxxxxxxxxxxx
NOTION_DATABASE_ID=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### Database ID

From a database URL like:
```
https://www.notion.so/myworkspace/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx?v=...
```

The database ID is: `xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`

---

## GitHub Wiki

### Setup

1. Create a Personal Access Token with `repo` scope
2. Ensure the repository has wiki enabled
3. Configure environment variables

### Environment Variables

```env
GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
GITHUB_REPO=owner/repository-name
```

---

## Obsidian

### Setup

Obsidian integration uses local file storage. Configure the vault path.

### Environment Variables

```env
OBSIDIAN_VAULT_PATH=/path/to/your/obsidian/vault
```

### Features

- Automatic frontmatter generation
- Wiki-style internal links
- Markdown file creation

---

## Confluence

### Setup

1. Create an API token at [Atlassian API Tokens](https://id.atlassian.com/manage-profile/security/api-tokens)
2. Get your space key from your Confluence space URL

### Environment Variables

```env
CONFLUENCE_BASE_URL=https://your-domain.atlassian.net
CONFLUENCE_USERNAME=your.email@example.com
CONFLUENCE_API_TOKEN=xxxxxxxxxxxxxxxxxxxxxxxx
CONFLUENCE_SPACE_KEY=YOURSPACE
```

### Notes

- Uses the Confluence REST API v2
- Creates pages in the specified space
- Supports Confluence storage format

---

## Slack

### Setup

1. Create a Slack App at [Slack API](https://api.slack.com/apps)
2. Enable Incoming Webhooks
3. Create a webhook for your channel

### Usage

Pass the webhook URL directly in the tool call:

```json
{
  "platform": "slack",
  "document": "# Update\n\nNew feature deployed!",
  "webhookUrl": "https://hooks.slack.com/services/T.../B.../xxx"
}
```

### Security

- Webhook URLs are validated to ensure they point to `hooks.slack.com`
- SSRF protection is enabled

---

## Discord

### Setup

1. Go to your Discord server settings
2. Navigate to Integrations > Webhooks
3. Create a new webhook and copy the URL

### Usage

Pass the webhook URL directly in the tool call:

```json
{
  "platform": "discord",
  "document": "# Update\n\nNew feature deployed!",
  "webhookUrl": "https://discord.com/api/webhooks/xxx/yyy"
}
```

### Security

- Webhook URLs are validated to ensure they point to `discord.com` or `discordapp.com`
- SSRF protection is enabled

---

## Configuration Validation

On startup, the MCP server validates all platform configurations and logs the status:

```
[INFO] Configuration validation complete
  - valid: true
  - configuredPlatforms: ["notion", "github-wiki"]

[WARN] confluence: Missing required env vars: CONFLUENCE_BASE_URL, CONFLUENCE_USERNAME
```

Use `isPlatformConfigured(platform)` to check if a platform is ready to use.
