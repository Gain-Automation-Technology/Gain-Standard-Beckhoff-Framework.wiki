# Version Control & Release Management

<div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 30px; border-radius: 12px; margin-bottom: 32px; color: white; text-align: center;">
  <h1 style="margin: 0; color: white; font-size: 32px; font-weight: 600;">🚀 Version Control & Release Management</h1>
  <p style="margin: 12px 0 0 0; opacity: 0.9; font-size: 18px;">Comprehensive workflow for managing library versions and releases</p>
</div>

<div style="background: #f8f9fa; border-left: 4px solid #28a745; padding: 20px; margin-bottom: 32px; border-radius: 0 8px 8px 0;">
  <div style="display: flex; align-items: center; margin-bottom: 12px;">
    <span style="font-size: 24px; margin-right: 12px;">📋</span>
    <strong style="font-size: 18px;">Workflow Overview</strong>
  </div>
  <p style="margin: 0; color: #495057;">This page describes the complete version control strategy for the Gain Beckhoff Library project, including branch management, versioning schema, and automated release processes.</p>
</div>

## 🌳 Branch Strategy

Our project follows a **GitFlow-inspired** workflow with automated version checking and release note generation:

### Main Branches

| Branch | Purpose | Version Updates | Deployment |
|--------|---------|----------------|------------|
| **Main** | Production releases | ✅ Major releases | 🟢 Stable |
| **Development** | Integration branch | ✅ Minor/Patch | 🟡 Testing |
| **Feature/** | New features | ❌ No version bump | 🔴 Development |
| **Hotfix/** | Critical fixes | ✅ Patch increment | 🟠 Emergency |

## 📊 Version Schema

We use **Semantic Versioning (SemVer)** with TwinCAT-specific extensions:

### Format: `MAJOR.MINOR.PATCH.BUILD`

- **MAJOR**: Breaking changes, API modifications
- **MINOR**: New features, backward compatible
- **PATCH**: Bug fixes, documentation updates  
- **BUILD**: Automated build number

## 📚 Current Library Versions

| Library | Current Version | Status |
|---------|----------------|---------|
| **** |  |  |
| **** |  |  |
| **** |  |  |
| **** |  |  |
| **** |  |  |
| **** |  |  |

## 🔄 Automated Pipelines

### 1. Version Check Pipeline (`version-check.yml`)

**Trigger**: Pull Requests  
**Purpose**: Validates version number increments

- ✅ Compares source and target branch versions
- ✅ Validates semantic versioning rules
- ✅ Blocks PRs with invalid version bumps
- ✅ Extracts version from .plcproj files

**Validation Rules:**

- Feature branches → Development: Minor or Patch increment
- Development → Main: Any valid increment
- Hotfix → Main: Patch increment only

### 2. Release Notes Generation (`generate-releasenotes.yml`)

**Trigger**: Pushes to `main`, `development`  
**Purpose**: Automatically generates release documentation

- 📝 Extracts commits since last release
- 📝 Categorizes changes (Features, Fixes, Breaking)
- 📝 Updates wiki ReleaseNotes pages
- 📝 Creates GitHub releases with artifacts

## 🎯 Release Process

### 1. Feature Development

```bash
# Create feature branch
git checkout -b feature/new-equipment-module

# Develop and test
# Update version in .plcproj if needed

# Create PR to development
# Version check pipeline validates changes
```

### 2. Release Preparation

```bash
# Merge features to development
git checkout development
git merge feature/new-equipment-module

# Update version for release
# Create PR to main
```

### 3. Production Release

```bash
# Merge to main triggers:
# ✅ Release notes generation
# ✅ Wiki documentation update
# ✅ GitHub release creation
# ✅ Artifact compilation
```

### 4. Hotfix Process

```bash
# Create hotfix from main
git checkout -b hotfix/critical-security-fix

# Apply fix and increment PATCH version
# Create PR to main (emergency process)
# After merge, sync back to development
```

## 🛠️ Developer Guidelines

### Version Update Checklist

Before creating a Pull Request:

- [ ] **Update `.plcproj` version** according to change type
- [ ] **Document changes** in commit messages
- [ ] **Test thoroughly** in development environment
- [ ] **Check dependencies** for compatibility
- [ ] **Update documentation** if API changes

### Commit Message Format

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

**Types:**

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation only
- `style`: Formatting changes
- `refactor`: Code restructuring
- `test`: Adding tests
- `chore`: Maintenance tasks

**Examples:**

```
feat(GBL): add new PackML state machine component

Add comprehensive PackML implementation with all 17 states
and transition logic according to ISA-TR88.00.02 standard.

Closes #123
```

## 📈 Release Metrics

### Current Release Cadence

- **Major Releases**: Every 6-12 months
- **Minor Releases**: Every 2-3 months  
- **Patch Releases**: As needed (weekly if required)
- **Hotfixes**: Emergency (same day)

### Quality Gates

| Gate | Requirement | Automated Check |
|------|-------------|-----------------|
| **Version Validation** | Semantic versioning rules | ✅ version-check.yml |
| **Build Success** | All libraries compile | ✅ CI pipeline |
| **Documentation** | Release notes generated | ✅ generate-releasenotes.yml |
| **Approval** | Code review completed | ✅ GitHub PR rules |

## 🔗 Related Resources

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 16px; margin-top: 24px;">
  <a href="ReleaseNotes" style="background: #f8f9fa; border: 1px solid #e1e5e9; border-radius: 8px; padding: 16px; text-decoration: none; color: inherit;">
    <strong>📋 Release Notes</strong><br>
    <span style="color: #6c757d;">View all version history and changes</span>
  </a>
  
  <a href="Gain-PLC-Standard" style="background: #f8f9fa; border: 1px solid #e1e5e9; border-radius: 8px; padding: 16px; text-decoration: none; color: inherit;">
    <strong>📐 PLC Standards</strong><br>
    <span style="color: #6c757d;">Development guidelines and conventions</span>
  </a>
  
  <a href="PLC-Library-documentation" style="background: #f8f9fa; border: 1px solid #e1e5e9; border-radius: 8px; padding: 16px; text-decoration: none; color: inherit;">
    <strong>📚 Library Documentation</strong><br>
    <span style="color: #6c757d;">Complete API and component reference</span>
  </a>
  
  <a href="How-to" style="background: #f8f9fa; border: 1px solid #e1e5e9; border-radius: 8px; padding: 16px; text-decoration: none; color: inherit;">
    <strong>🛠️ How-to Guides</strong><br>
    <span style="color: #6c757d;">Step-by-step implementation guides</span>
  </a>
</div>

---

<div style="margin-top: 48px; padding-top: 24px; border-top: 2px solid #e1e5e9; text-align: center; color: #8b949e;">
  <p style="margin: 0; font-size: 14px;">
    <em>Generated: 15-10-2025 11:09 UTC +02:00</em> • 
    <a href="https://github.com/Gain-Automation-Technology/Gain-Beckhoff-Library-V2" style="color: #0969da; text-decoration: none;">View Repository</a>
  </p>
</div>