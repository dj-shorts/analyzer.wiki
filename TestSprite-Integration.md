# TestSprite Integration

Complete guide for integrating TestSprite test reporting platform with DJ Shorts Analyzer test suite.

## 🎯 Overview

TestSprite provides:
- **Rich Test Reporting**: Screenshots, videos, logs
- **Historical Tracking**: Test trends over time
- **Flaky Test Detection**: Automatic identification
- **Team Collaboration**: Shared test results
- **Analytics**: Test suite health metrics

## 📊 Current Test Suite

We have **~200 tests** across multiple suites:

| Test Suite | Tests | Description |
|------------|-------|-------------|
| `test_analyzer.py` | ~10 | Core analyzer functionality |
| `test_beats.py` | ~15 | Beat detection algorithms |
| `test_cancellation_e3.py` | ~30 | Signal handling & cleanup |
| `test_integration_f2.py` | ~80 | End-to-end workflows |
| `test_json_schema_e1.py` | ~20 | Schema validation |
| `test_motion_epic_c.py` | ~15 | Motion analysis |
| `test_performance_f3.py` | ~20 | Performance benchmarks |
| `test_progress_events_e2.py` | ~25 | Progress tracking |
| `test_prometheus_metrics_g1.py` | ~30 | Metrics collection |
| `test_setup.py` | ~10 | Setup scripts |

## 🚀 Quick Start

### Prerequisites

1. **TestSprite Account**
   - Sign up at https://testsprite.com
   - Create project "dj-shorts-analyzer"
   - Get API key from Settings

2. **Install TestSprite SDK**
   ```bash
   uv add testsprite
   ```

### Configuration

#### 1. Environment Variables

```bash
# .env
TESTSPRITE_API_KEY=your_api_key_here
TESTSPRITE_PROJECT_ID=dj-shorts-analyzer
TESTSPRITE_ENABLED=true
```

#### 2. Test Configuration

```python
# conftest.py
import pytest
import os

def pytest_configure(config):
    if os.getenv('TESTSPRITE_ENABLED'):
        import testsprite
        testsprite.configure(
            api_key=os.getenv('TESTSPRITE_API_KEY'),
            project_id=os.getenv('TESTSPRITE_PROJECT_ID')
        )
```

#### 3. Test Markers

```python
# Mark slow tests
@pytest.mark.slow
def test_large_video_analysis():
    pass

# Mark integration tests
@pytest.mark.integration
def test_full_pipeline():
    pass

# Mark performance tests
@pytest.mark.performance
def test_benchmark_analysis():
    pass
```

## 🧪 Running Tests with TestSprite

### Basic Usage

```bash
# Enable TestSprite
export TESTSPRITE_ENABLED=true

# Run all tests
uv run pytest -v

# Run specific test suite
uv run pytest tests/test_integration_f2.py -v

# Run with TestSprite reporting
uv run pytest --testsprite
```

### Advanced Usage

```bash
# Run tests with custom configuration
uv run pytest --testsprite --testsprite-config=testsprite.yml

# Run tests with specific environment
uv run pytest --testsprite --env=production

# Run tests with custom tags
uv run pytest --testsprite --tags=integration,performance
```

## 📊 Test Reporting

### Dashboard Access

- **URL**: https://app.testsprite.com/dj-shorts/analyzer
- **Login**: Use your TestSprite account
- **Project**: dj-shorts-analyzer

### Report Features

#### Test Results
- **Pass/Fail Status**: Visual test results
- **Execution Time**: Performance metrics
- **Error Details**: Stack traces and logs
- **Screenshots**: Visual test evidence

#### Analytics
- **Test Trends**: Historical performance
- **Flaky Tests**: Automatic detection
- **Coverage Reports**: Code coverage analysis
- **Performance Metrics**: Benchmark tracking

#### Team Collaboration
- **Shared Results**: Team access to reports
- **Comments**: Test result discussions
- **Notifications**: Failure alerts
- **Integration**: GitHub/CI integration

## 🔧 Configuration Options

### TestSprite Configuration File

```yaml
# testsprite.yml
project:
  name: "DJ Shorts Analyzer"
  description: "AI-powered music video highlight extraction"

environments:
  - name: "local"
    description: "Local development"
  - name: "ci"
    description: "GitHub Actions CI"
  - name: "production"
    description: "Production deployment"

test_categories:
  - name: "unit"
    description: "Unit tests"
  - name: "integration"
    description: "Integration tests"
  - name: "performance"
    description: "Performance benchmarks"

reporting:
  screenshots: true
  videos: true
  logs: true
  coverage: true
```

### Environment-Specific Settings

```python
# conftest.py
import os

@pytest.fixture(scope="session")
def testsprite_config():
    return {
        "environment": os.getenv("TEST_ENV", "local"),
        "tags": ["analyzer", "v0.4.0"],
        "metadata": {
            "python_version": "3.11",
            "os": os.name,
            "ci": os.getenv("CI", "false")
        }
    }
```

## 📈 Performance Tracking

### Benchmark Tests

```python
# tests/test_performance_f3.py
import pytest
import time
from testsprite import benchmark

@pytest.mark.performance
def test_analysis_performance():
    start_time = time.time()
    
    # Run analysis
    result = analyzer.analyze("data/test_video.mp4")
    
    execution_time = time.time() - start_time
    
    # Record benchmark
    benchmark.record(
        name="analysis_performance",
        value=execution_time,
        unit="seconds",
        threshold=10.0  # Fail if > 10 seconds
    )
    
    assert execution_time < 10.0
```

### Performance Regression Detection

```python
@pytest.mark.performance
def test_memory_usage():
    import psutil
    import os
    
    process = psutil.Process(os.getpid())
    memory_before = process.memory_info().rss
    
    # Run analysis
    analyzer.analyze("data/test_video.mp4")
    
    memory_after = process.memory_info().rss
    memory_used = memory_after - memory_before
    
    # Record memory usage
    benchmark.record(
        name="memory_usage",
        value=memory_used,
        unit="bytes",
        threshold=2 * 1024 * 1024 * 1024  # 2GB limit
    )
```

## 🔍 Test Analytics

### Test Suite Health

TestSprite provides insights into:
- **Test Stability**: Pass/fail ratios
- **Performance Trends**: Execution time changes
- **Coverage Trends**: Code coverage over time
- **Flaky Tests**: Tests with inconsistent results

### Custom Metrics

```python
# tests/test_analytics.py
import pytest
from testsprite import metrics

@pytest.mark.analytics
def test_analysis_quality():
    result = analyzer.analyze("data/test_video.mp4")
    
    # Record custom metrics
    metrics.record("clips_generated", len(result.clips))
    metrics.record("analysis_accuracy", result.accuracy_score)
    metrics.record("user_satisfaction", result.user_rating)
```

## 🚀 CI/CD Integration

### GitHub Actions Integration

```yaml
# .github/workflows/test.yml
name: Test with TestSprite

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      
      - name: Install dependencies
        run: |
          pip install uv
          uv sync --all-extras
      
      - name: Run tests with TestSprite
        env:
          TESTSPRITE_API_KEY: ${{ secrets.TESTSPRITE_API_KEY }}
          TESTSPRITE_ENABLED: true
        run: |
          uv run pytest --testsprite -v
```

### Test Results Integration

```yaml
# .github/workflows/test.yml
- name: Upload TestSprite Results
  uses: testsprite/upload-results@v1
  with:
    api-key: ${{ secrets.TESTSPRITE_API_KEY }}
    project-id: dj-shorts-analyzer
    environment: ci
```

## 🔧 Troubleshooting

### Common Issues

#### TestSprite Not Enabled
```bash
# Check environment variable
echo $TESTSPRITE_ENABLED

# Enable TestSprite
export TESTSPRITE_ENABLED=true
```

#### API Key Issues
```bash
# Verify API key
curl -H "Authorization: Bearer $TESTSPRITE_API_KEY" \
     https://api.testsprite.com/v1/projects
```

#### Test Results Not Uploading
```bash
# Check network connectivity
ping api.testsprite.com

# Verify project ID
echo $TESTSPRITE_PROJECT_ID
```

### Debug Mode

```bash
# Enable debug logging
export TESTSPRITE_DEBUG=true

# Run tests with verbose output
uv run pytest --testsprite -vvv
```

## 📊 Best Practices

### Test Organization

1. **Group Related Tests**: Use test classes and modules
2. **Use Descriptive Names**: Clear test function names
3. **Add Test Documentation**: Docstrings for complex tests
4. **Mark Test Categories**: Use pytest markers

### Performance Testing

1. **Set Realistic Thresholds**: Based on actual performance
2. **Test Different Scenarios**: Various input sizes
3. **Monitor Trends**: Track performance over time
4. **Alert on Regression**: Set up notifications

### Reporting

1. **Include Context**: Environment and configuration info
2. **Add Screenshots**: Visual evidence for UI tests
3. **Log Important Events**: Debug information
4. **Share Results**: Team collaboration

## 🔗 Related Documentation

- [Testing Guide](Testing-Guide) - General testing information
- [CI/CD Pipeline](CI-CD-Pipeline) - Automated testing
- [Setup Guide](Setup-Guide) - Development environment
- [Home](Home) - Project overview
