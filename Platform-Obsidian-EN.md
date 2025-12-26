# Obsidian Integration Guide

Automatically save markdown files to your local Obsidian Vault.

## Setup

### 1. Find Vault Path

Get the absolute path to your Obsidian Vault folder.

**Mac:**
```
/Users/username/Documents/ObsidianVault
```

**Windows:**
```
C:\Users\username\Documents\ObsidianVault
```

### 2. Set Environment Variable

```env
OBSIDIAN_VAULT_PATH=/Users/username/Documents/ObsidianVault
```

## Usage

### Ask Claude

```
"Create a session log and save to Obsidian"
```

### Direct Call

```typescript
await publishDocument({
  document: "# Session Log\n\nContent here...",
  title: "2024-01-15 Session",
  platform: "obsidian"
});
```

## Result

- Markdown file created in Vault
- Auto-generated Frontmatter:
  ```yaml
  ---
  title: "Document Title"
  created: "2024-01-15T10:30:00.000Z"
  tags: [vibe-coding, mcp]
  ---
  ```
- Returns file path

## Supported Features

| Feature | Support |
|---------|---------|
| File creation | ✅ |
| Frontmatter | ✅ |
| Wiki links | ✅ |
| Subdirectories | ✅ |
| Tags | ✅ |

## Options

```typescript
{
  vaultPath: "/custom/vault/path",  // Use different Vault
  filename: "custom-name.md"         // Specify filename
}
```

## Folder Structure Example

```
ObsidianVault/
├── vibe-coding/
│   ├── 2024-01-15-session.md
│   ├── 2024-01-16-session.md
│   └── architecture.md
└── ...
```

## Troubleshooting

### "ENOENT: no such file or directory"
- Verify Vault path exists
- Use absolute path, not relative

### "EACCES: permission denied"
- Check write permissions for the folder

### File not visible in Obsidian
- Refresh Vault in Obsidian (Cmd/Ctrl + R)
- Verify file is in correct Vault folder
