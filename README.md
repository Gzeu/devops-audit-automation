# DevOps Audit Automation Suite

🚀 **Complete DevOps audit automation tools for continuous quality assessment**

A comprehensive suite of production-ready tools for automating DevOps project audits, including Python analyzers, Bash scripts, and Git hooks for continuous quality monitoring.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Bash 4.0+](https://img.shields.io/badge/bash-4.0+-green.svg)](https://www.gnu.org/software/bash/)

## 🎯 Features

- **🔍 Comprehensive Analysis**: Git health, dependencies, testing, CI/CD, Docker, security
- **⚡ Multiple Tools**: Choose from quick (10s), detailed (30s), or complete (2min) audits
- **📊 Smart Scoring**: Automatic quality scoring with actionable recommendations  
- **🔄 CI/CD Integration**: Ready-to-use pipelines for GitHub Actions, GitLab CI, Jenkins
- **🎣 Git Hooks**: Automated pre-commit checks for continuous quality
- **🌐 Cross-Platform**: Works on Linux, macOS, Windows (WSL)
- **📈 Metrics & Reports**: Lines of code, file counts, detailed analytics

## 🚀 Quick Start

### 1. Clone and Setup

```bash
# Clone the repository
git clone https://github.com/Gzeu/devops-audit-automation.git
cd devops-audit-automation

# Make scripts executable
chmod +x *.sh
```

### 2. Run Your First Audit

```bash
# Quick health check (10 seconds)
./quick-health-check.sh

# Detailed Python analysis (30 seconds)
python3 devops-analyzer.py

# Complete audit (2 minutes)
./quality-audit-script.sh
```

### 3. Install Git Hooks (Optional)

```bash
# Install pre-commit hook for automatic checks
cp git-hooks/pre-commit .git/hooks/pre-commit
chmod +x .git/hooks/pre-commit

# Now audits run automatically before each commit!
git add .
git commit -m "Your changes"  # ← Audit runs automatically
```

## 📋 Available Tools

| Tool | Language | Speed | Use Case |
|------|----------|-------|----------|
| [**quick-health-check.sh**](quick-health-check.sh) | Bash | 10s | Rapid CI/CD checks |
| [**devops-analyzer.py**](devops-analyzer.py) | Python | 30s | Detailed metrics |
| [**quality-audit-script.sh**](quality-audit-script.sh) | Bash | 2min | Complete audit |

### 🔍 Quick Health Check

**Perfect for CI/CD pipelines** - Fast verification of essential DevOps practices.

```bash
./quick-health-check.sh
```

**Checks:**
- ✅ Git repository health
- ✅ Documentation (README, CHANGELOG)
- ✅ Dependencies and lock files
- ✅ Test files and directories
- ✅ CI/CD configuration
- ✅ Docker setup
- ✅ Security basics

### 🐍 Python DevOps Analyzer

**Detailed analysis with metrics** - Advanced scoring and recommendations.

```bash
python3 devops-analyzer.py
```

**Features:**
- 📊 Code metrics (lines, files, languages)
- 🎯 Smart project type detection
- 📈 Detailed scoring (0-15 points)
- 🔧 Actionable recommendations
- 📱 Cross-platform compatibility

### 📋 Complete Quality Audit

**Comprehensive audit** - Everything you need for quality assessment.

```bash
./quality-audit-script.sh
```

**Includes:**
- 📁 Project structure analysis
- 🔢 Quantitative metrics
- 🧪 Testing framework detection
- 🔒 Security vulnerability scanning
- 📦 Dependency analysis
- 🔄 CI/CD pipeline verification
- 📊 Quality scoring (0-100 points)

## 🔧 Integration Examples

### GitHub Actions

```yaml
# .github/workflows/audit.yml
name: DevOps Audit
on: [push, pull_request]

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    
    - name: Run DevOps Audit
      run: |
        chmod +x quick-health-check.sh
        ./quick-health-check.sh
        python3 devops-analyzer.py
```

### GitLab CI

```yaml
# .gitlab-ci.yml
audit:
  stage: test
  script:
    - chmod +x quick-health-check.sh
    - ./quick-health-check.sh
    - python3 devops-analyzer.py
  only:
    - main
    - merge_requests
```

### Jenkins Pipeline

```groovy
pipeline {
    agent any
    stages {
        stage('DevOps Audit') {
            steps {
                sh 'chmod +x quick-health-check.sh'
                sh './quick-health-check.sh'
                sh 'python3 devops-analyzer.py'
            }
        }
    }
}
```

## 📊 Sample Output

### Quick Health Check Results:

```
🚀 QUICK DEVOPS HEALTH CHECK
==========================
✅ Git repository initialized
✅ README.md exists
✅ Node.js project detected (package.json)
✅ Test files found (12 files)
✅ GitHub Actions (3 workflows)
✅ Dockerfile present
✅ Docker Compose configured

📊 HEALTH SCORE: 9/10
🟢 EXCELLENT HEALTH - Keep up the great work!
```

### Python Analyzer Results:

```
🚀 DEVOPS PROJECT ANALYZER
========================================
📁 PROJECT STRUCTURE:
✅ Git repository detected
✅ Documentation exists

📊 CODE METRICS:
📈 Total lines of code: 2,847
📄 Source files analyzed: 23

📊 HEALTH SCORE: 13/15
🟢 EXCELLENT - Outstanding DevOps practices!
```

## 🎯 Supported Project Types

| Language/Framework | Detection | Package Manager | Testing |
|-------------------|-----------|-----------------|----------|
| **Node.js** | package.json | npm, yarn | Jest, Mocha |
| **Python** | requirements.txt, pyproject.toml | pip, pipenv, poetry | pytest, unittest |
| **Java** | pom.xml, build.gradle | Maven, Gradle | JUnit, TestNG |
| **Go** | go.mod | Go modules | go test |
| **Rust** | Cargo.toml | Cargo | cargo test |
| **PHP** | composer.json | Composer | PHPUnit |
| **Ruby** | Gemfile | Bundler | RSpec, Minitest |
| **C#** | *.csproj | NuGet | xUnit, NUnit |

## ⚙️ Configuration

### Customizing Checks

Edit the scripts to add your specific requirements:

```bash
# In quick-health-check.sh - Add custom checks
check_file_exists "your-config.yml" "Custom Configuration"

# In devops-analyzer.py - Modify scoring
self.max_score = 20  # Increase maximum score

# In quality-audit-script.sh - Add new file patterns
count_files "*.yaml" "YAML Configuration Files"
```

### Environment Variables

```bash
# Set audit strictness level
export AUDIT_LEVEL="strict"  # strict, normal, relaxed

# Skip certain checks
export SKIP_SECURITY_SCAN="true"

# Custom scoring weights
export WEIGHT_TESTS="30"  # Default: 25
export WEIGHT_DOCS="25"   # Default: 20
```

## 🏆 Quality Scoring

### Score Ranges:

- **🟢 90-100**: Excellent - Production ready
- **🟡 70-89**: Good - Minor improvements needed
- **🟠 50-69**: Fair - Several areas need attention  
- **🔴 0-49**: Poor - Significant improvements required

### Scoring Criteria:

| Category | Weight | Max Points |
|----------|--------|------------|
| **Documentation** | 20% | 20 points |
| **Project Config** | 20% | 20 points |
| **Testing** | 25% | 25 points |
| **CI/CD** | 20% | 20 points |
| **Security** | 15% | 15 points |

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

### Quick Contributing Steps:

1. Fork the repository
2. Create your feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m 'Add amazing feature'`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🔒 Security

For security concerns, please review our [Security Policy](SECURITY.md).

## 📞 Support

- 🐛 **Issues**: [GitHub Issues](https://github.com/Gzeu/devops-audit-automation/issues)
- 💬 **Discussions**: [GitHub Discussions](https://github.com/Gzeu/devops-audit-automation/discussions)
- 📧 **Email**: support@example.com

## 🌟 Star History

If this project helps you, please consider giving it a ⭐!

---

**Made with ❤️ for the DevOps community**