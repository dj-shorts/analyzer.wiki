# CI/CD Pipeline

Complete guide for Continuous Integration and Continuous Deployment pipelines using GitHub Actions.

## 🎯 Overview

The CI/CD pipeline consists of:
- **Code Quality**: Linting and formatting checks
- **Testing**: Automated test execution
- **Security**: Vulnerability scanning
- **Docker**: Image building and publishing
- **Performance**: Regression detection

## 📊 Pipeline Architecture

```
┌─────────────────────────────────────────────────────────┐
│                   GitHub Actions                         │
│                                                          │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────┐│
│  │   Lint   │  │   Test   │  │ Security │  │ Docker ││
│  │          │  │          │  │          │  │        ││
│  │ • ruff   │  │ • pytest │  │ • bandit │  │ • build││
│  │ • black  │  │ • coverage│  │ • safety │  │ • push ││
│  │ • mypy   │  │ • 3.11/12│  │ • trivy  │  │ • scan ││
│  └──────────┘  └──────────┘  └──────────┘  └────────┘│
│                                                          │
│  Status: ✅ Pass | ❌ Fail | ⚠️ Warning                 │
└─────────────────────────────────────────────────────────┘
```

## 🚀 Workflows

### 1. CI Workflow (`.github/workflows/ci.yml`)

**Triggers:**
- Push to `main` or `release/*` branches
- Pull requests to `main` or `release/*`

**Jobs:**

#### Lint Job
```yaml
- Checkout code
- Setup Python 3.11
- Install uv
- Run ruff (linter)
- Run black (formatter)
- Run mypy (type checker)
```

#### Test Job
```yaml
- Matrix: Python 3.11, 3.12
- Install system dependencies (ffmpeg)
- Install uv and dependencies
- Run pytest with coverage
- Upload coverage to Codecov
```

#### Docker Job
```yaml
- Build Docker image
- Test Docker image
- Cache layers for faster builds
```

### 2. Security Workflow (`.github/workflows/security.yml`)

**Triggers:**
- Push to `main` or `release/*` branches
- Pull requests to `main` or `release/*`
- Weekly schedule (Sundays)

**Security Scans:**
- **Bandit**: Python security issues
- **Safety**: Known vulnerabilities
- **Trivy**: Container vulnerabilities
- **CodeQL**: Static analysis

### 3. Docker Publish Workflow (`.github/workflows/docker-publish.yml`)

**Triggers:**
- Push tags (releases)
- Manual dispatch

**Actions:**
- Build multi-platform images
- Push to GitHub Container Registry
- Generate SBOM (Software Bill of Materials)

## 🔧 Configuration

### Environment Variables

Required secrets in GitHub repository:

```yaml
# GitHub Container Registry
GHCR_TOKEN: ${{ secrets.GITHUB_TOKEN }}

# Codecov (optional)
CODECOV_TOKEN: ${{ secrets.CODECOV_TOKEN }}
```

### Workflow Permissions

```yaml
permissions:
  contents: read
  security-events: write
  actions: read
```

## 📈 Quality Gates

### Code Quality Requirements

- **Ruff**: No linting errors
- **Black**: Code properly formatted
- **MyPy**: No type errors (warnings allowed)

### Test Requirements

- **Coverage**: Minimum 80% test coverage
- **All Tests**: Must pass on Python 3.11 and 3.12
- **Integration Tests**: End-to-end pipeline tests

### Security Requirements

- **Bandit**: No high-severity security issues
- **Safety**: No known vulnerabilities
- **Trivy**: No critical container vulnerabilities

## 🚀 Deployment

### Automatic Deployment

**Release Process:**
1. Create and push a git tag (e.g., `v0.4.0`)
2. GitHub Actions automatically:
   - Builds Docker image
   - Publishes to GitHub Container Registry
   - Creates GitHub release

**Manual Deployment:**
```bash
# Trigger manual workflow
gh workflow run docker-publish.yml

# Or create release manually
gh release create v0.4.0 --generate-notes
```

### Production Deployment

**Using GitHub Container Registry:**
```bash
# Pull latest image
docker pull ghcr.io/dj-shorts/analyzer:latest

# Run in production
docker run --rm \
  -v /data/videos:/data \
  -v /data/clips:/clips \
  ghcr.io/dj-shorts/analyzer:latest \
  python -m analyzer.cli /data/video.mp4 --clips 6 --export-video
```

## 🔍 Monitoring & Debugging

### Workflow Status

Check workflow status:
```bash
# View recent runs
gh run list

# View specific run
gh run view <run-id>

# View failed runs
gh run list --status failure
```

### Logs and Artifacts

- **Logs**: Available in GitHub Actions UI
- **Artifacts**: Test reports, coverage data, security scans
- **Notifications**: Email notifications for failures

### Common Issues

#### Build Failures
```bash
# Check Docker build logs
gh run view --log-failed

# Common fixes:
# 1. Update dependencies
uv lock --upgrade

# 2. Fix linting issues
uv run ruff check src/ tests/ --fix
uv run black src/ tests/

# 3. Fix type errors
uv run mypy src/
```

#### Test Failures
```bash
# Run tests locally
uv run pytest -v

# Run specific test
uv run pytest tests/test_analyzer.py -v

# Check coverage
uv run pytest --cov=src --cov-report=html
```

## 📊 Metrics & Reporting

### Test Coverage

- **Codecov Integration**: Automatic coverage reporting
- **Coverage Reports**: HTML reports in artifacts
- **Coverage Trends**: Track coverage over time

### Security Reports

- **Bandit Report**: JSON format in artifacts
- **Safety Report**: Known vulnerability scan results
- **Trivy Report**: Container security scan

### Performance Metrics

- **Build Time**: Track CI/CD pipeline duration
- **Test Duration**: Monitor test execution time
- **Docker Build**: Image size and build time

## 🔄 Best Practices

### Branch Strategy

```bash
# Feature development
git checkout -b feature/new-feature
git push origin feature/new-feature

# Release preparation
git checkout -b release/v0.4.0
git push origin release/v0.4.0

# Hotfixes
git checkout -b hotfix/critical-bug
git push origin hotfix/critical-bug
```

### Commit Messages

Follow conventional commits:
```bash
# Feature
git commit -m "feat: add motion analysis support"

# Bug fix
git commit -m "fix: resolve audio extraction timeout"

# Documentation
git commit -m "docs: update Docker setup guide"

# Breaking change
git commit -m "feat!: remove automatic video download"
```

### Pull Request Process

1. **Create PR**: From feature branch to `main`
2. **CI Checks**: Wait for all workflows to pass
3. **Code Review**: Address reviewer feedback
4. **Merge**: Squash and merge to `main`

## 🛠️ Local Development

### Pre-commit Hooks

Install pre-commit hooks:
```bash
# Install pre-commit
pip install pre-commit

# Install hooks
pre-commit install

# Run on all files
pre-commit run --all-files
```

### Local Testing

```bash
# Run all checks locally
uv run ruff check src/ tests/
uv run black --check src/ tests/
uv run mypy src/
uv run pytest

# Run Docker build locally
docker build -f config/Dockerfile -t dj-shorts/analyzer:test .
docker run --rm dj-shorts/analyzer:test python -m analyzer.cli --help
```

## 🔗 Related Documentation

- [Docker Guide](Docker-Guide) - Container deployment
- [Setup Guide](Setup-Guide) - Development environment
- [Monitoring Setup](Monitoring-Setup) - Production monitoring
- [Home](Home) - Project overview
