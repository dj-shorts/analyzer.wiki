# Testing Guide

Comprehensive guide for running tests and ensuring code quality in DJ Shorts Analyzer.

## 🧪 Test Suite Overview

The test suite includes:
- **Unit Tests**: Individual component testing
- **Integration Tests**: End-to-end pipeline testing
- **Performance Tests**: Benchmarking and optimization
- **Regression Tests**: Known issue prevention

## 📊 Test Statistics

- **Total Tests**: ~200 tests
- **Unit Tests**: 163 tests
- **Integration Tests**: 15+ tests
- **Performance Tests**: 10+ benchmarks
- **Coverage**: 80%+ code coverage

## 🚀 Running Tests

### Basic Test Execution

```bash
# Run all tests
uv run pytest

# Run with verbose output
uv run pytest -v

# Run specific test file
uv run pytest tests/test_analyzer.py

# Run specific test
uv run pytest tests/test_analyzer.py::test_analyzer_pipeline -v
```

### Test Categories

#### Unit Tests
```bash
# Audio processing tests
uv run pytest tests/test_audio.py

# Beat detection tests
uv run pytest tests/test_beats.py

# Motion analysis tests
uv run pytest tests/test_motion.py

# Peak detection tests
uv run pytest tests/test_peaks.py
```

#### Integration Tests
```bash
# Full pipeline tests
uv run pytest tests/test_integration_f2.py

# Performance tests
uv run pytest tests/test_performance_f3.py

# Cancellation tests
uv run pytest tests/test_cancellation_e3.py
```

#### Schema Validation Tests
```bash
# JSON schema tests
uv run pytest tests/test_json_schema_e1.py
```

### Coverage Analysis

```bash
# Run tests with coverage
uv run pytest --cov=src --cov-report=term

# Generate HTML coverage report
uv run pytest --cov=src --cov-report=html

# View coverage report
open htmlcov/index.html
```

## 🔧 Test Configuration

### Test Environment Setup

```bash
# Install test dependencies
uv sync --all-extras

# Verify test environment
uv run pytest --collect-only
```

### Test Data

Test data is located in:
- `data/test_video.mp4` - Small test video
- `data/test_video_1080p.mp4` - High-quality test video
- `data/test_short.mp4` - Short clip for quick tests

### Environment Variables

```bash
# Enable verbose logging
export PYTHONPATH=src
export ANALYZER_VERBOSE=1

# Test with specific video
export TEST_VIDEO_PATH=data/test_video.mp4
```

## 📈 Performance Testing

### Benchmark Tests

```bash
# Run performance benchmarks
uv run pytest tests/test_performance_f3.py -v

# Profile specific functions
uv run python deploy/profile_performance.py
```

### Memory Profiling

```bash
# Memory usage analysis
uv run pytest tests/test_performance_f3.py::test_memory_usage -v

# Memory profiling with mprof
uv run mprof run python -m analyzer.cli data/test_video.mp4 --clips 3
uv run mprof plot
```

### Load Testing

```bash
# Multiple concurrent analyses
uv run pytest tests/test_performance_f3.py::test_concurrent_analysis -v
```

## 🐛 Debugging Tests

### Verbose Output

```bash
# Maximum verbosity
uv run pytest -vvv

# Show print statements
uv run pytest -s

# Show local variables on failure
uv run pytest -l
```

### Test Debugging

```bash
# Run single test with debugger
uv run pytest tests/test_analyzer.py::test_analyzer_pipeline -v --pdb

# Stop on first failure
uv run pytest -x

# Run failed tests only
uv run pytest --lf
```

### Test Isolation

```bash
# Run tests in random order
uv run pytest --random-order

# Run tests in parallel
uv run pytest -n auto
```

## 🔍 Test Categories

### Epic Coverage

#### Epic A: Base Analyzer (A1-A7)
- **A1**: Project initialization ✅
- **A2**: Audio extraction ✅
- **A3**: Novelty detection ✅
- **A4**: Peak picking ✅
- **A5**: Seed timestamps ✅
- **A6**: Segment building ✅
- **A7**: Results output ✅

#### Epic B: Beat Quantization (B1-B2)
- **B1**: Beat detection ✅
- **B2**: Beat alignment ✅

#### Epic C: Motion Analysis (C1)
- **C1**: Optical flow ✅

#### Epic D: Video Export (D1-D3)
- **D1**: Multi-format export ✅
- **D2**: Auto-reframe ✅
- **D3**: Object tracking ✅

#### Epic E: Quality Assurance (E1-E3)
- **E1**: JSON schema validation ✅
- **E2**: Progress events ✅
- **E3**: Cancellation handling ✅

#### Epic F: Testing Suite (F1-F3)
- **F1**: Unit tests ✅
- **F2**: Integration tests ✅
- **F3**: Performance tests ✅

#### Epic G: Monitoring (G1)
- **G1**: Prometheus metrics ✅

#### Epic H: Deployment (H1-H3)
- **H1**: Docker support ✅
- **H2**: CI/CD pipeline ✅
- **H3**: Production deployment ✅

## 🧪 TestSprite Integration

### Advanced Testing with TestSprite

```bash
# Enable TestSprite
export TESTSPRITE_ENABLED=true

# Run tests with TestSprite
uv run pytest -v

# View results in TestSprite dashboard
open https://app.testsprite.com/dj-shorts/analyzer
```

### TestSprite Features

- **Test Reporting**: Comprehensive test results
- **Performance Tracking**: Benchmark comparisons
- **Regression Detection**: Automatic failure detection
- **Test Analytics**: Detailed test metrics

## 🔧 Continuous Integration

### GitHub Actions Testing

The CI pipeline runs:
- **Lint Tests**: Code quality checks
- **Unit Tests**: All unit tests on Python 3.11/3.12
- **Integration Tests**: End-to-end testing
- **Docker Tests**: Container functionality

### Local CI Simulation

```bash
# Run all CI checks locally
uv run ruff check src/ tests/
uv run black --check src/ tests/
uv run mypy src/
uv run pytest --cov=src --cov-report=xml
```

## 📊 Test Metrics

### Coverage Requirements

- **Minimum Coverage**: 80%
- **Critical Modules**: 90%+ coverage
- **New Code**: 100% coverage required

### Performance Benchmarks

- **Audio Extraction**: < 2 seconds for 1-minute video
- **Novelty Detection**: < 1 second for 1-minute audio
- **Peak Picking**: < 0.1 seconds
- **Video Export**: < 5 seconds per clip

### Quality Gates

- **All Tests Pass**: Required for merge
- **Coverage Threshold**: 80% minimum
- **Performance Regression**: < 10% slowdown
- **Memory Usage**: < 2GB peak

## 🐛 Common Test Issues

### Test Failures

#### Permission Errors
```bash
# Fix file permissions
chmod -R 755 data/
chmod -R 755 clips/
```

#### Missing Dependencies
```bash
# Install system dependencies
sudo apt install ffmpeg libsm6 libxext6

# Install Python dependencies
uv sync --all-extras
```

#### Test Data Issues
```bash
# Verify test videos exist
ls -la data/test_*.mp4

# Download test video if missing
yt-dlp -f "best[height<=720]" -o "data/test_video.mp4" "https://youtube.com/watch?v=EXAMPLE"
```

### Performance Issues

#### Slow Tests
```bash
# Run tests in parallel
uv run pytest -n auto

# Skip slow tests
uv run pytest -m "not slow"
```

#### Memory Issues
```bash
# Limit memory usage
uv run pytest --maxfail=1

# Run tests individually
uv run pytest tests/test_analyzer.py::test_analyzer_pipeline
```

## 🔗 Related Documentation

- [Setup Guide](Setup-Guide) - Development environment
- [CI/CD Pipeline](CI-CD-Pipeline) - Automated testing
- [TestSprite Integration](TestSprite-Integration) - Advanced testing
- [Home](Home) - Project overview
