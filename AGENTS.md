# AGENTS.md - ClipSuite Project Guide for AI Agents

> This document provides structured information about the ClipSuite project for AI agents to quickly understand the codebase, architecture, and development guidelines.

---

## 1. 🎯 Project Overview

**Project Name:** ClipSuite
**Type:** Visual Studio Code Extension
**Publisher:** utocode
**Extension ID:** utocode.clipsuite
**License:** GNU General Public License v2.0

### Purpose
ClipSuite is a comprehensive VS Code extension that enhances developer productivity through advanced clipboard management, cross-device synchronization, and collaboration features.

### Core Features
1. **Multiple Clipboards** - Manage multiple independent clipboard instances with persistent storage
2. **ActionClip** - JavaScript-based string manipulation and text transformation engine
3. **Telegram Integration** - Send code snippets, images, and files via Telegram bots with automated workflows
4. **GitHub Synchronization** - Sync clipboards across devices using GitHub repositories with version control
5. **Snippet Management** - Language-specific code snippet library with quick insertion

### Repository Type
This is a **documentation repository** containing:
- User documentation (README.md)
- Marketing assets (images, icons)
- License information
- Configuration examples

**Note:** The actual TypeScript source code is NOT present in this repository. This repo serves as the public-facing documentation and marketing materials for the extension.

---

## 2. 🛠️ Tech Stack (Tech Stack)

### Primary Technologies
- **Language:** TypeScript
- **Platform:** Visual Studio Code Extension API
- **Runtime:** Node.js (bundled with VS Code)

### Build & Development Tools
- **Package Manager:** npm/yarn
- **Linter:** ESLint (.eslintrc.json)
- **Type Checking:** TypeScript Compiler (tsconfig.json)
- **Build Output:** Compiled JavaScript with source maps

### External Integrations
- **Git:** GitHub API for repository synchronization
- **Telegram:** Telegram Bot API for messaging
- **File System:** Node.js fs module for clipboard persistence

### Configuration Format
- **Settings:** JSON (VS Code settings.json)
- **Data Storage:** JSON files for clipboards and snippets
- **Platform Support:** Windows, macOS, Linux

---

## 3. 🏗️ Architecture and Project Structure

### Current Repository Structure
```
/home/user/clipsuite/
├── .git/                      # Git repository metadata
├── .gitignore                 # Git ignore patterns
├── .vscodeignore              # VS Code packaging exclusions
├── LICENSE                    # GNU GPL v2.0
├── README.md                  # Korean user documentation (detailed)
├── AGENTS.md                  # This file - AI agent guide
└── images/
    ├── icon.png               # Extension marketplace icon
    └── guide/
        ├── basic.png          # Basic usage guide screenshot
        ├── clipsuite.png      # Main features showcase
        └── clipsync.png       # GitHub sync feature guide
```

### Expected Source Code Structure (Not in this repo)
```
[Typical VS Code Extension Structure]
├── src/                       # TypeScript source files
│   ├── extension.ts           # Extension entry point
│   ├── clipboards/            # Clipboard management modules
│   ├── telegram/              # Telegram bot integration
│   ├── github/                # GitHub sync functionality
│   ├── snippets/              # Snippet management
│   └── actionclip/            # String operation engine
├── out/                       # Compiled JavaScript output
├── dist/                      # Bundled extension for distribution
├── package.json               # Extension manifest and dependencies
├── tsconfig.json              # TypeScript configuration
└── .eslintrc.json             # Linting rules
```

### Extension Architecture Concepts

**1. Extension Activation**
- Activates on VS Code startup or when ClipSuite commands are triggered
- Registers commands, context menus, and status bar items

**2. Configuration Management**
- Reads from `settings.json` under `clipsuite.*` namespace
- Supports platform-specific overrides (Windows/Mac)
- Hot-reloads on settings changes

**3. Data Persistence**
- Each clipboard stored as separate JSON file
- File paths configurable per platform
- Atomic writes to prevent corruption

**4. Synchronization Flow**
```
User Action → Clipboard Update → Local File Write → Git Commit → Push to Remote
                                                                      ↓
Remote Changes ← Git Pull ← Interval Timer ← Background Sync Process
```

**5. Telegram Integration Flow**
```
User Selection → Context Menu → Extension Command → Telegram API Call → Post-Action Execution
```

---

## 4. 🔑 Core Domain Concepts

### Domain Model

#### Clipboard Instance
```typescript
interface ClipboardConfig {
  name: string;              // Unique identifier
  filepath: string;          // Primary storage path (Windows)
  description?: string;      // Human-readable description
  template?: string;         // Template ID for initialization
  mac?: {
    filepath: string;        // macOS override path
  };
}
```

#### Git Configuration
```typescript
interface GitConfig {
  repoPath: string;          // GitHub repository URL (SSH/HTTPS)
  localHome: string;         // Local clone directory
  token: string;             // GitHub Personal Access Token
  userName: string;          // Git commit author name
  userEmail: string;         // Git commit author email
  intervalSyncTime: number;  // Sync interval in minutes
  mac?: {
    localHome?: string;      // macOS local directory override
    userName?: string;       // macOS username override
    intervalSyncTime?: number;
  };
}
```

#### Snippet Definition
```typescript
interface SnippetConfig {
  name: string;              // Snippet collection name
  filepath: string;          // JSON file path
  description?: string;      // Collection description
  extension: string;         // Target file extension (e.g., "ts", "java")
}
```

#### Telegram Bot
```typescript
interface TelegramConfig {
  enabled: boolean;          // Enable/disable this bot
  token: string;             // Telegram Bot API token
  chatId: string;            // Target chat/channel ID
  dataDir: string;           // Directory for file attachments
  description?: string;      // Bot description
  postActions?: PostAction[]; // Actions to execute after sending
  mac?: {
    enabled?: boolean;
    dataDir?: string;
  };
}

interface PostAction {
  actionClipId: string;      // ActionClip identifier
  action: string;            // Action type (copyClip, pasteClip, etc.)
  clip: string;              // Target clipboard name
}
```

### Key Workflows

#### 1. Multi-Clipboard Workflow
- User selects active clipboard from toolbar
- Copy/paste operations use active clipboard
- Data persisted to configured JSON file
- Changes synced to GitHub if configured

#### 2. GitHub Sync Workflow
- Background timer triggers at `intervalSyncTime` intervals
- Extension performs `git pull` to fetch remote changes
- Local changes committed and pushed automatically
- Merge conflicts handled via configurable strategy

#### 3. Telegram Send Workflow
- User triggers "Send to Telegram" command
- Selected text/file sent via Telegram Bot API
- Post-actions executed in sequence
- Success/failure notifications displayed

#### 4. ActionClip Transformation
- User selects text and invokes string operation
- JavaScript expression evaluated in sandboxed context
- Result replaces selected text
- Operation logged for undo/redo

---

## 5. 📜 Coding Guidelines and Rules (Must-Do & Don'ts)

### ✅ Must-Do

#### Code Organization
- **Modular Design:** Separate concerns into distinct modules (clipboards, telegram, github, snippets)
- **Configuration Validation:** Always validate user settings before use
- **Error Handling:** Wrap async operations in try-catch with user-friendly error messages
- **Platform Awareness:** Check `process.platform` and use platform-specific configurations

#### VS Code Extension Best Practices
- **Command Registration:** Register all commands in `package.json` and `extension.ts`
- **Context Keys:** Use `when` clauses for context-aware command availability
- **Status Bar:** Update status bar to reflect current clipboard state
- **Output Channel:** Log important operations to dedicated output channel for debugging

#### Data Integrity
- **Atomic Writes:** Use temporary files and rename to prevent corruption
- **JSON Validation:** Validate JSON structure before parsing
- **Backup Strategy:** Create backups before destructive operations
- **Path Normalization:** Use `path.resolve()` for all file paths

#### Security
- **Token Storage:** Never log tokens or sensitive data
- **Input Sanitization:** Sanitize user input before executing ActionClip JavaScript
- **Git Credentials:** Use tokens instead of passwords
- **Telegram Security:** Validate chat IDs before sending

#### Performance
- **Lazy Loading:** Load clipboard data only when accessed
- **Debouncing:** Debounce file system writes to prevent thrashing
- **Background Processing:** Run sync operations in background without blocking UI
- **Memory Management:** Dispose of resources properly on extension deactivation

### ❌ Don'ts

#### Anti-Patterns
- **Don't** block the main thread with synchronous I/O operations
- **Don't** store sensitive tokens in clipboard files
- **Don't** assume file paths exist without verification
- **Don't** ignore Git merge conflicts (implement resolution strategy)
- **Don't** use hard-coded paths (always use configuration)

#### Security Violations
- **Don't** execute arbitrary user code without sandboxing (ActionClip)
- **Don't** expose GitHub tokens in logs or error messages
- **Don't** send data to Telegram without user confirmation
- **Don't** allow path traversal attacks in file operations

#### UX Mistakes
- **Don't** show technical error messages to users (translate to user-friendly language)
- **Don't** fail silently (always notify user of failures)
- **Don't** modify user files without confirmation
- **Don't** interrupt workflow with unnecessary prompts

#### Git Operations
- **Don't** force push without user confirmation
- **Don't** commit without proper author information
- **Don't** sync if authentication fails
- **Don't** leave repository in inconsistent state

---

## 6. ⚙️ Configuration and Environment

### VS Code Settings Schema

All ClipSuite settings are under the `clipsuite` namespace in VS Code's `settings.json`:

```json
{
  "clipsuite.clips": {
    "[ClipboardName]": ClipboardConfig
  },
  "clipsuite.gitConfig": {
    "[ConfigName]": GitConfig
  },
  "clipsuite.snippets": {
    "[LanguageName]": SnippetConfig
  },
  "clipsuite.telegrams": {
    "[BotName]": TelegramConfig
  }
}
```

### Environment Requirements

#### Development Environment
- **Node.js:** v14.x or higher
- **VS Code:** v1.60.0 or higher
- **TypeScript:** v4.x
- **Git:** v2.x for GitHub sync features

#### Runtime Dependencies
- **fs/promises:** Node.js file system operations
- **child_process:** For Git command execution
- **https:** For Telegram Bot API calls
- **path:** Cross-platform path handling

### File System Locations

#### Clipboard Files
- **Windows:** `C:\GitHubHome\*.json` (configurable)
- **macOS:** `/Users/{username}/workspace/myclips/*.json` (configurable)
- **Linux:** User-defined via configuration

#### Git Repositories
- **Local Clone:** Configured via `gitConfig.localHome`
- **Remote:** GitHub repositories specified in `gitConfig.repoPath`

### External API Requirements

#### GitHub API
- **Authentication:** Personal Access Token with `repo` scope
- **Rate Limits:** Standard GitHub API rate limits apply
- **Permissions:** Read/write access to configured repository

#### Telegram Bot API
- **Token:** Obtained from @BotFather
- **Chat ID:** Numeric ID or @username for channels
- **Rate Limits:** 30 messages per second per bot

### Platform-Specific Considerations

#### Windows
- Path separators: Use `\` or double-backslash `\\` in JSON
- Git installation: Verify Git is in PATH
- Line endings: CRLF (handle in Git config)

#### macOS
- Path format: `/Users/username/...`
- Git: Pre-installed or via Xcode Command Line Tools
- Permissions: May require full disk access for certain paths

#### Linux
- Path format: `/home/username/...`
- Git: Install via package manager
- File permissions: Ensure write access to configured directories

### Configuration Validation Checklist

- [ ] All file paths are absolute and exist
- [ ] Platform-specific overrides are correctly formatted
- [ ] GitHub token has correct permissions
- [ ] Telegram bot token is valid and active
- [ ] Sync intervals are reasonable (>= 1 minute)
- [ ] No path traversal vulnerabilities in file paths
- [ ] JSON files are valid and properly formatted

---

## Development Workflow (For Extension Development)

### Initial Setup
1. Clone source repository (not this documentation repo)
2. Run `npm install` to install dependencies
3. Configure `settings.json` with test clipboards
4. Press F5 in VS Code to launch Extension Development Host

### Testing
1. **Manual Testing:** Use Extension Development Host
2. **Unit Tests:** Test individual modules in isolation
3. **Integration Tests:** Test GitHub sync and Telegram integration with mock servers
4. **Platform Tests:** Verify behavior on Windows, macOS, and Linux

### Building
1. Compile TypeScript: `npm run compile`
2. Bundle extension: `vsce package`
3. Test .vsix package in clean VS Code instance
4. Publish to marketplace: `vsce publish`

### Debugging
- Use VS Code debugger with breakpoints in TypeScript source
- Check output channel: "ClipSuite" for logs
- Monitor file system for clipboard file changes
- Inspect Git repository state for sync issues

---

## Common Implementation Patterns

### Pattern 1: Platform-Specific Configuration Resolution
```typescript
function resolveConfig(config: ClipboardConfig): string {
  if (process.platform === 'darwin' && config.mac?.filepath) {
    return config.mac.filepath;
  }
  return config.filepath;
}
```

### Pattern 2: Async File Operations with Error Handling
```typescript
async function saveClipboard(filepath: string, data: any): Promise<void> {
  try {
    const tempPath = filepath + '.tmp';
    await fs.writeFile(tempPath, JSON.stringify(data, null, 2), 'utf-8');
    await fs.rename(tempPath, filepath);
  } catch (error) {
    vscode.window.showErrorMessage(`Failed to save clipboard: ${error.message}`);
    throw error;
  }
}
```

### Pattern 3: Git Sync with Retry Logic
```typescript
async function syncWithGithub(config: GitConfig): Promise<void> {
  const maxRetries = 3;
  for (let attempt = 0; attempt < maxRetries; attempt++) {
    try {
      await gitPull(config);
      await gitCommitAndPush(config);
      return;
    } catch (error) {
      if (attempt === maxRetries - 1) throw error;
      await sleep(Math.pow(2, attempt) * 1000);
    }
  }
}
```

### Pattern 4: Telegram Send with Post-Actions
```typescript
async function sendToTelegram(
  config: TelegramConfig,
  content: string
): Promise<void> {
  await telegramAPI.sendMessage(config.token, config.chatId, content);

  if (config.postActions) {
    for (const action of config.postActions) {
      await executePostAction(action);
    }
  }
}
```

---

## Troubleshooting Guide for AI Agents

### Issue: Clipboard not persisting
- **Check:** File path exists and is writable
- **Check:** JSON format is valid
- **Check:** No file system permissions issues

### Issue: GitHub sync failing
- **Check:** Git is installed and accessible
- **Check:** Token has correct permissions
- **Check:** Repository exists and is accessible
- **Check:** No merge conflicts in repository

### Issue: Telegram messages not sending
- **Check:** Bot token is valid
- **Check:** Chat ID is correct
- **Check:** Bot is member of target chat
- **Check:** Internet connectivity

### Issue: Platform-specific paths not working
- **Check:** Platform detection logic is correct
- **Check:** Path format matches platform (\ vs /)
- **Check:** Paths are absolute, not relative

---

## Quick Reference

### File Paths (Documentation Repository)
- README (Korean): `/home/user/clipsuite/README.md`
- This guide: `/home/user/clipsuite/AGENTS.md`
- License: `/home/user/clipsuite/LICENSE`
- Images: `/home/user/clipsuite/images/`

### Extension Metadata
- Marketplace: https://marketplace.visualstudio.com/items?itemName=utocode.clipsuite
- Publisher: utocode
- License: GNU GPL v2.0

### Key Configuration Namespaces
- Clipboards: `clipsuite.clips`
- GitHub Sync: `clipsuite.gitConfig`
- Snippets: `clipsuite.snippets`
- Telegram Bots: `clipsuite.telegrams`

---

**Last Updated:** 2025-11-01
**Document Version:** 1.0
**Target Audience:** AI Agents and Automated Development Tools
