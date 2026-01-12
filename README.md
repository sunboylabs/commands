# SCMD Official Commands Repository

The official command repository for [scmd](https://github.com/scmd/scmd) - a powerful CLI tool that brings AI capabilities to your command line.

## Overview

This repository contains 100+ curated commands and templates organized into categories to help you leverage AI for common development tasks. All commands are designed to work with various AI models including GPT-4, Claude, and local models like Qwen.

## Quick Start

### Installation

Add this repository to your scmd installation:

```bash
scmd repo add official https://raw.githubusercontent.com/scmd/commands/main
```

### Update Commands

Sync to get the latest commands:

```bash
scmd repo sync
```

### List Available Commands

```bash
scmd list
```

## Command Categories

This repository includes 100+ commands across 8 categories:

### Git Workflow (15 commands)
Git operations, commit messages, branch management, and workflow automation.

**Examples:**
```bash
git diff | scmd commit-conventional
scmd merge-conflict resolve
scmd branch-cleanup --dry-run
```

### Code Analysis (15 commands)
Code review, refactoring suggestions, complexity analysis, and bug detection.

**Examples:**
```bash
scmd security-review src/auth.js
cat main.py | scmd refactor-suggest
scmd code-explain algorithm.go
```

### DevOps (15 commands)
Docker, Kubernetes, CI/CD, infrastructure as code, and deployment optimization.

**Examples:**
```bash
scmd docker-optimize Dockerfile
scmd k8s-manifest generate --service web --port 8080
cat .github/workflows/ci.yml | scmd ci-cd-optimize
```

### Documentation (10 commands)
Generate READMEs, API docs, changelogs, and improve documentation quality.

**Examples:**
```bash
scmd readme-generate
scmd api-docs generate src/api/
scmd changelog-update --from v1.0.0
```

### Debugging (10 commands)
Error analysis, stack trace interpretation, performance profiling, and troubleshooting.

**Examples:**
```bash
scmd error-explain "TypeError: Cannot read property 'id' of undefined"
cat stack_trace.txt | scmd stack-trace analyze
scmd memory-leak detect app.py
```

### Data Processing (10 commands)
JSON/CSV manipulation, SQL optimization, regex generation, and data transformation.

**Examples:**
```bash
cat data.json | scmd json-transform --filter 'users'
scmd sql-optimize query.sql
scmd regex-generate --pattern 'email addresses'
```

### Security (15 commands)
Security audits, vulnerability scanning, OWASP compliance, and secure coding practices.

**Examples:**
```bash
scmd owasp-audit src/
scmd sql-injection detect login.php
scmd secrets-scan --recursive
```

### Shell Utilities (10 commands)
Shell scripting help, command explanations, pipeline building, and system administration.

**Examples:**
```bash
scmd command-explain "find . -name '*.log' -mtime +7 -delete"
scmd script-improve backup.sh
scmd pipeline-build --task "find large files and compress them"
```

## Templates

The repository includes 10 reusable templates that can be applied to various commands:

- **git-conventional** - Conventional commit message generation
- **security-owasp** - OWASP Top 10 security review
- **performance-analysis** - Performance optimization analysis
- **api-design** - REST API design review
- **testing** - Test coverage and generation
- **documentation** - Documentation generation
- **beginner-explain** - Code explanation for beginners
- **code-review** - General code review
- **devops-best-practices** - DevOps best practices review
- **debugging** - Debugging and error analysis

### Using Templates

Templates can be applied to commands using the `--template` flag:

```bash
cat login.js | scmd review --template security-owasp
scmd explain algorithm.py --template beginner-explain
scmd review Dockerfile --template devops-best-practices
```

## Usage Examples

### Basic Command

```bash
# Generate a conventional commit message
git diff | scmd commit-conventional
```

### With Arguments

```bash
# Review specific file
scmd security-review src/auth.js
```

### With Flags

```bash
# Generate commit with specific type
git diff | scmd commit-conventional --type feat
```

### Chaining Commands

```bash
# Optimize SQL and explain the improvements
cat slow_query.sql | scmd sql-optimize | scmd explain
```

## Configuration

### Model Selection

Configure your preferred AI model:

```bash
scmd config set model gpt-4
scmd config set model claude-3-opus
scmd config set model qwen2.5-7b
```

### Custom Templates

You can override built-in templates with your own:

```bash
scmd template create my-review --based-on code-review
scmd template edit my-review
```

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on:

- Adding new commands
- Creating templates
- Testing requirements
- Pull request process

## Repository Structure

See [REPO_STRUCTURE.md](REPO_STRUCTURE.md) for detailed documentation on:

- Directory organization
- File naming conventions
- Command specification format
- Template specification format
- Best practices

## License

MIT License - see [LICENSE](LICENSE) for details

## Links

- **Main Project**: https://github.com/scmd/scmd
- **Documentation**: https://scmd.dev/docs
- **Issue Tracker**: https://github.com/scmd/commands/issues
- **Discussions**: https://github.com/scmd/commands/discussions

## Support

- Star the repository if you find it useful
- Report issues or request features via GitHub Issues
- Share your custom commands with the community
- Contribute improvements via Pull Requests

---

Built with love by the scmd community
