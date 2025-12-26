# Security

Security features and best practices for Vibe Coding MCP.

## Security Features (v2.2)

### Path Traversal Prevention

All file operations validate paths to prevent directory traversal attacks.

```typescript
// Validates that filePath stays within allowedDir
validatePathWithinDirectory(filePath, allowedDir)
```

**Protection Against:**
- `../` path traversal
- Absolute path injection
- Symlink attacks (via path normalization)

### SSRF Protection

Webhook URLs are validated against allowed hosts.

```typescript
// Validates URL against allowed hosts
validateWebhookUrl(url, SLACK_ALLOWED_HOSTS)  // ["hooks.slack.com"]
validateWebhookUrl(url, DISCORD_ALLOWED_HOSTS) // ["discord.com", "discordapp.com"]
```

**Protection Against:**
- Internal network access
- Cloud metadata endpoints
- Unauthorized external hosts

### Network Timeout

All external requests use AbortController-based timeouts.

```typescript
// 30 second default timeout
fetchWithRetry(url, options, {
  timeout: 30000,
  retries: 3,
  retryDelay: 1000
})
```

**Features:**
- Configurable timeout (default 30s)
- Automatic request cancellation
- Prevents hanging connections

### Retry Logic

Network failures are handled with exponential backoff.

```typescript
// Exponential backoff: 1s, 2s, 4s
fetchWithRetry(url, options, {
  retries: 3,
  retryDelay: 1000,
  retryOn: [502, 503, 504]
})
```

**Features:**
- Configurable retry count
- Exponential delay
- Only retries on specific status codes

---

## Security Features (v2.1)

### Command Injection Prevention

External commands use `spawn` instead of `exec`:

```typescript
// Safe: Arguments are passed as array
spawn('git', ['push', 'origin', 'main'])

// Unsafe: exec with string concatenation
exec(`git push origin ${branch}`)  // NOT USED
```

### Input Validation

All tool inputs are validated with Zod schemas:

```typescript
const schema = z.object({
  platform: z.enum(['notion', 'github-wiki', 'obsidian']),
  document: z.string().min(1),
  title: z.string().optional()
});
```

### Filename Sanitization

Filenames are sanitized to prevent injection:

```typescript
sanitizeFilename(filename, maxLength)
// Removes: null bytes, path separators, control characters
// Limits: maximum length (default 200)
```

---

## Best Practices

### Environment Variables

1. **Never commit secrets** - Use `.env` files (add to `.gitignore`)
2. **Use minimal permissions** - Only grant necessary scopes to API tokens
3. **Rotate regularly** - Periodically rotate API keys and tokens

### API Keys

| Platform | Required Permissions |
|----------|---------------------|
| Notion | Read/Write content, Read user information |
| GitHub | `repo` scope for wiki access |
| Confluence | Page creation in target space |

### Webhook Security

1. **Keep URLs secret** - Treat webhook URLs as secrets
2. **Use HTTPS only** - Never use HTTP webhooks
3. **Verify hosts** - URLs are validated against allowed hosts

---

## Reporting Security Issues

If you discover a security vulnerability, please:

1. **Do not** create a public GitHub issue
2. Email security concerns to the maintainers
3. Provide detailed reproduction steps

We will respond within 48 hours and work on a fix.
