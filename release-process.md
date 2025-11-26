# Release Process

The **amina** project employs a fully automated release workflow powered by **semantic-release**. This process standardizes versioning, generates changelogs, and publishes releases to GitHub based on commit message conventions. By automating these tasks, the project ensures consistent, predictable, and reliable releases.

The core of this process is driven by commit messages that follow the **Gitmoji** and **Conventional Commits** specifications. Each commit to the **main** branch triggers the release pipeline, which analyzes the commits, determines the next semantic version, updates project files, and creates a corresponding GitHub release.

**Sources:** release.config.js, CHANGELOG.md, package.json, src/commands/bot/bot.ts, scripts/vps.sh, app.json

## Automated Release Workflow with `semantic-release`

The entire release process is orchestrated by **semantic-release**, configured in `release.config.js`. It executes a series of plugins in a specific order to perform analysis, versioning, and publishing tasks. The process is configured to run only on the **main** branch.

**Sources:** release.config.js:2

### Core Configuration

```javascript
module.exports = {
  branches: ['main'],
  plugins: [
    'semantic-release-gitmoji',
    ['@semantic-release/commit-analyzer', { /* config */ }],
    '@semantic-release/release-notes-generator',
    '@semantic-release/changelog',
    ['@semantic-release/exec', { /* config */ }],
    '@semantic-release/github',
    '@semantic-release/git'
  ]
};
```

## `semantic-release` Plugins

The automation is made possible by a chain of plugins, each responsible for a specific stage of the release.

| Plugin | Role |
|--------|------|
| **semantic-release-gitmoji** | Analyzes commit messages with Gitmojis to determine release type (major, minor, patch) |
| **@semantic-release/commit-analyzer** | Secondary analyzer following conventional commit standards |
| **@semantic-release/release-notes-generator** | Generates release notes based on conventional commit types |
| **@semantic-release/changelog** | Updates `CHANGELOG.md` with newly generated release notes |
| **@semantic-release/exec** | Executes shell command to update `version` field in `package.json` |
| **@semantic-release/github** | Creates GitHub release, uploads assets, comments on related issues/PRs |
| **@semantic-release/git** | Commits updated `package.json` and `CHANGELOG.md` back to repository |

## Commit Message Conventions

### Gitmoji Format

Commits follow the Gitmoji specification, using emoji prefixes:

| Emoji | Code | Meaning | Version Impact |
|-------|------|---------|-----------------|
| ✨ | `:sparkles:` | New feature | Minor bump |
| 🐛 | `:bug:` | Bug fix | Patch bump |
| 💥 | `:boom:` | Breaking change | Major bump |
| 📝 | `:memo:` | Documentation | No release |
| 🎨 | `:art:` | Code style | No release |
| ♻️ | `:recycle:` | Refactoring | No release |
| 🚀 | `:rocket:` | Performance | Patch bump |
| ⬆️ | `:arrow_up:` | Dependency upgrade | Patch bump |
| 🔒 | `:lock:` | Security fix | Patch bump |

### Conventional Commits

Commits also follow conventional commit structure for semantic analysis:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- **feat:** Feature (minor bump)
- **fix:** Bug fix (patch bump)
- **perf:** Performance improvement (patch bump)
- **refactor:** Code refactoring (no release)
- **docs:** Documentation (no release)
- **chore:** Maintenance (no release)
- **test:** Testing (no release)

**Breaking Changes:**
Add `BREAKING CHANGE:` in footer for major version bump.

**Example:**
```
✨ feat(ai): add memory persistence to Discord servers

- Implement semantic search for memory retrieval
- Add TTL-based memory expiration
- Store embeddings in Upstash Vector DB

BREAKING CHANGE: Memory API endpoint changed from /memory/get to /memory/search
```

## Release Triggering

### Automatic Triggers

Releases are automatically triggered when:

1. **Commits pushed to main branch** - CI/CD pipeline runs semantic-release
2. **Pull requests merged** - Contributing commits trigger analysis
3. **Version bump detected** - New semantic version identified

### Manual Triggers

While typically automatic, releases can be manually triggered:

```bash
# Using npm
npm run release

# Using semantic-release directly
semantic-release --debug
```

## Release Process Flow

### Step 1: Commit Analysis
- Analyzes all commits since last release
- Gitmoji analyzer determines commit type
- Conventional Commits analyzer validates structure
- Determines next semantic version

### Step 2: Release Notes Generation
- Creates formatted release notes
- Groups commits by type (features, fixes, etc.)
- Includes commit hashes and authors
- Generates summary of changes

### Step 3: Changelog Update
- Prepends new version section to `CHANGELOG.md`
- Includes release date and version
- Lists all changes in organized format
- Maintains historical record

**Sources:** CHANGELOG.md format

### Step 4: Version Update
- Updates `package.json` version field
- Executes configured shell commands
- Updates other version references

### Step 5: GitHub Release
- Creates GitHub release page
- Uploads release assets (if any)
- Tags the commit with version
- Publishes release notes
- Makes release searchable on GitHub

**Sources:** release.config.js:github configuration

### Step 6: Git Commit
- Commits updated files back to repository
- Includes updated `package.json` and `CHANGELOG.md`
- Uses automated commit message
- Pushes changes to origin

## Version Numbering

The project follows **Semantic Versioning (semver)**: `MAJOR.MINOR.PATCH`

### Version Bumping Rules

- **Major (X.0.0):** Breaking changes or incompatible API modifications
- **Minor (0.X.0):** New features added in backward-compatible manner
- **Patch (0.0.X):** Bug fixes and patches, no new features
- **No Release:** Documentation, style, or non-code changes

**Example progression:**
- v1.0.0 (initial release)
- v1.1.0 (new feature added)
- v1.1.1 (bug fix)
- v2.0.0 (breaking change)

## Changelog Management

### CHANGELOG.md Structure

```markdown
# Changelog

All notable changes to this project will be documented in this file.

## [2.1.0] - 2025-11-26

### Added
- ✨ New AI memory persistence feature
- ✨ Support for emoji reactions in commands

### Fixed
- 🐛 Memory retrieval timeout issue
- 🐛 Database connection pooling error

### Changed
- 🎨 Refactored command handler architecture

### Removed
- Deprecated `/memory/legacy` endpoint

## [2.0.0] - 2025-11-10

### Added
- 💥 Completely new UI interaction system (BREAKING)

### BREAKING CHANGES
- UI handler API changed from `handleUI` to `handleCustomId`
```

### Viewing Changelog

Users can view the changelog through:

1. **GitHub Release Page** - Navigate to Releases section
2. **Inline Command** - Use `/bot changelog` command
3. **Repository File** - Browse `CHANGELOG.md` in main branch

## Release Commands Available

### `/bot changelog`
Fetches and displays the latest 2 versions from the GitHub changelog:

```
/bot changelog
```

Returns formatted embed with recent releases, changes, and improvements.

**Sources:** src/commands/bot/bot.ts:153-210

## GitHub Integration

### Release Page Elements

Each GitHub release includes:

- **Release Title** - Version number and date
- **Release Notes** - Formatted changelog from semantic-release
- **Tag** - Git tag for version reference
- **Assets** - Attached files (if configured)
- **Download Links** - Source code archives

### Issue & PR Linking

- Commits referencing issues automatically link releases
- Closed issues show release information
- Pull requests display version they were merged in

## Best Practices for Releases

### 1. Commit Messages Matter
- Use clear, descriptive commit messages
- Include appropriate Gitmoji emoji
- Follow conventional commit format
- Reference issues/PRs when relevant

### 2. Break Intentionally
- Only use 💥 for actual breaking changes
- Document breaking changes clearly
- Provide migration guide
- Notify users in release notes

### 3. Test Before Pushing
- Ensure code is tested locally
- Verify commit messages are correct
- Check that CI/CD pipeline passes
- Never force-push to main

### 4. Review Releases
- Monitor GitHub Releases page
- Verify changelog accuracy
- Check version bumping logic
- Announce significant releases

## Deployment After Release

Once a release is created, deployment scripts can be triggered:

### VPS Deployment

After a release is published, the new version is available for deployment:

```bash
./scripts/vps.sh user@your-vps-ip /opt/amina
```

The deployment script will:
1. Clone the latest repository state
2. Checkout the new release tag
3. Build Docker images with new version
4. Deploy containers with latest release

**Sources:** scripts/vps.sh

### Docker Image Updates

Released versions trigger Docker image builds:
- `vikshan/amina:latest` - Points to most recent release
- `vikshan/amina:v2.1.0` - Tagged with specific version
- `vikshan/amina:main` - Bleeding edge development

## Troubleshooting Releases

### Release Not Triggering

**Check:**
- Commits are pushed to `main` branch
- Commit messages follow convention (include Gitmoji)
- CI/CD pipeline has completed successfully
- `semantic-release` dependencies installed

### Version Bump Incorrect

**Check:**
- Commit types match intended version bump
- Breaking changes marked with 💥 or `BREAKING CHANGE:`
- No duplicate commits in history
- Plugin configuration correct

### Changelog Not Updated

**Check:**
- `@semantic-release/changelog` plugin enabled
- `CHANGELOG.md` file exists in repo
- Write permissions for git commits
- No conflicting git hooks

## Source Files Reference

The following files were used as context for generating this page:

- release.config.js
- CHANGELOG.md
- package.json
- src/commands/bot/bot.ts
- scripts/vps.sh
- app.json
