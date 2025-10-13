# Contributing to DevOps Audit Project

We love your input! We want to make contributing to this project as easy and transparent as possible, whether it's:

- Reporting a bug
- Discussing the current state of the code
- Submitting a fix
- Proposing new features
- Becoming a maintainer

## We Develop with GitHub

We use GitHub to sync code, to track issues and feature requests, as well as accept pull requests.

## We Use [GitHub Flow](https://guides.github.com/introduction/flow/index.html)

Pull requests are the best way to propose changes to the codebase. We actively welcome your pull requests:

1. Fork the repo and create your branch from `main`.
2. If you've added code that should be tested, add tests.
3. If you've changed APIs, update the documentation.
4. Ensure the test suite passes.
5. Make sure your code lints.
6. Issue that pull request!

## Any Contributions You Make Will Be Under the MIT Software License

In short, when you submit code changes, your submissions are understood to be under the same [MIT License](http://choosealicense.com/licenses/mit/) that covers the project. Feel free to contact the maintainers if that's a concern.

## Report Bugs Using GitHub's [Issue Tracker](../../issues)

We use GitHub issues to track public bugs. Report a bug by [opening a new issue](../../issues/new); it's that easy!

**Great Bug Reports** tend to have:

- A quick summary and/or background
- Steps to reproduce
  - Be specific!
  - Give sample code if you can
- What you expected would happen
- What actually happens
- Notes (possibly including why you think this might be happening, or stuff you tried that didn't work)

## Use a Consistent Coding Style

### For Python Code
- Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/)
- Use meaningful variable names
- Add docstrings for functions and classes
- Use type hints where appropriate

### For Bash Scripts
- Use 4 spaces for indentation
- Quote variables to prevent word splitting
- Use `#!/bin/bash` shebang
- Include error handling with `set -e`

### For Documentation
- Use Markdown for documentation
- Include code examples
- Keep line length under 100 characters
- Use clear, concise language

## Development Setup

### Prerequisites
- Python 3.8+
- Bash 4.0+
- Git 2.20+
- Node.js 16+ (for testing examples)

### Local Development
1. Clone the repository
2. Run initial audit: `./quality-audit-script.sh`
3. Test changes: `python3 devops-analyzer.py`
4. Validate with quick check: `./quick-health-check.sh`

## Testing

### Running Tests
```bash
# Test Python analyzer
python3 -m pytest tests/

# Test Bash scripts
bash tests/test-bash-scripts.sh

# Integration test
./run-full-audit.sh
```

### Adding Tests
- Add Python tests to `tests/test_analyzer.py`
- Add Bash tests to `tests/test-bash-scripts.sh`
- Ensure tests cover new functionality

## License

By contributing, you agree that your contributions will be licensed under its MIT License.

## References

This document was adapted from the open-source contribution guidelines for [Facebook's Draft](https://github.com/facebook/draft-js/blob/a9316a723f9e918afde44dea68b5f9f39b7d9b00/CONTRIBUTING.md)