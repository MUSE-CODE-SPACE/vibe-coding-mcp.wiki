# Obsidian 연동 가이드

로컬 Obsidian Vault에 마크다운 파일을 자동으로 저장합니다.

## 설정 방법

### 1. Vault 경로 확인

Obsidian Vault 폴더의 절대 경로를 확인합니다.

**Mac:**
```
/Users/username/Documents/ObsidianVault
```

**Windows:**
```
C:\Users\username\Documents\ObsidianVault
```

### 2. 환경변수 설정

```env
OBSIDIAN_VAULT_PATH=/Users/username/Documents/ObsidianVault
```

## 사용 예시

### Claude에게 요청

```
"오늘 세션 로그 만들어서 Obsidian에 저장해줘"
```

### 직접 호출

```typescript
await publishDocument({
  document: "# Session Log\n\nContent here...",
  title: "2024-01-15 Session",
  platform: "obsidian"
});
```

## 결과

- Vault에 마크다운 파일 생성
- 자동 Frontmatter 추가:
  ```yaml
  ---
  title: "Document Title"
  created: "2024-01-15T10:30:00.000Z"
  tags: [vibe-coding, mcp]
  ---
  ```
- 파일 경로 반환

## 지원 기능

| 기능 | 지원 |
|------|------|
| 파일 생성 | ✅ |
| Frontmatter | ✅ |
| Wiki 링크 | ✅ |
| 하위 폴더 | ✅ |
| 태그 | ✅ |

## 옵션

```typescript
{
  vaultPath: "/custom/vault/path",  // 다른 Vault 사용
  filename: "custom-name.md"         // 파일명 지정
}
```

## 폴더 구조 예시

```
ObsidianVault/
├── vibe-coding/
│   ├── 2024-01-15-session.md
│   ├── 2024-01-16-session.md
│   └── architecture.md
└── ...
```

## 문제 해결

### "ENOENT: no such file or directory"
- Vault 경로가 존재하는지 확인
- 절대 경로를 사용했는지 확인

### "EACCES: permission denied"
- 해당 폴더에 쓰기 권한이 있는지 확인

### 파일이 Obsidian에 안 보임
- Obsidian에서 Vault 새로고침 (Cmd/Ctrl + R)
- 파일이 올바른 Vault 폴더에 있는지 확인
