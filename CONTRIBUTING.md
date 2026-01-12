# Contributing to SCMD Commands

Thank you for your interest in contributing to the official scmd commands repository! This document provides guidelines and instructions for contributing.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How to Contribute](#how-to-contribute)
- [Command Guidelines](#command-guidelines)
- [Template Guidelines](#template-guidelines)
- [Testing Requirements](#testing-requirements)
- [Pull Request Process](#pull-request-process)
- [Style Guide](#style-guide)

## Code of Conduct

We are committed to providing a welcoming and inclusive environment. Please be respectful and constructive in all interactions.

### Our Standards

- Be respectful and inclusive
- Accept constructive criticism gracefully
- Focus on what is best for the community
- Show empathy towards others

## How to Contribute

There are several ways to contribute:

1. **Add new commands** - Create commands for common development tasks
2. **Improve existing commands** - Enhance prompts, add examples, fix issues
3. **Create templates** - Design reusable templates for command patterns
4. **Improve documentation** - Help others understand and use commands
5. **Report issues** - Identify bugs or suggest improvements
6. **Test commands** - Verify commands work with different models

## Command Guidelines

### Command Structure

Commands must follow this YAML structure:

```yaml
name: command-name
version: 1.0.0
description: Clear description of what the command does
category: category-name
author: your-name or organization
license: MIT

template:
  name: template-name
  variables:
    Variable1: "{{.stdin}}"
    Variable2: "{{.flag}}"

args:
  - name: arg-name
    description: Argument description
    required: false

flags:
  - name: flag-name
    description: Flag description
    required: false

examples:
  - "command usage example 1"
  - "command usage example 2"
```

### Command Requirements

1. **Naming**
   - Use lowercase with hyphens (kebab-case)
   - Be descriptive and concise
   - Follow category naming patterns

2. **Description**
   - Clear and concise (1-2 sentences)
   - Explain what the command does, not how
   - Include use cases when helpful

3. **Examples**
   - Provide at least 2 examples
   - Show real-world usage
   - Include pipe examples where relevant
   - Demonstrate flags and arguments

4. **Variables**
   - Map to template variables correctly
   - Use stdin for piped input
   - Use clear variable names

### Category Guidelines

Commands should fit into one of these categories:

- **git** - Git operations and workflow
- **code** - Code analysis and improvement
- **devops** - Infrastructure and deployment
- **docs** - Documentation generation
- **debug** - Debugging and troubleshooting
- **data** - Data processing and transformation
- **security** - Security analysis and auditing
- **shell** - Shell scripting and system utilities

If your command doesn't fit, propose a new category in your PR.

## Template Guidelines

### Template Structure

Templates must follow this YAML structure:

```yaml
name: template-name
version: "1.0"
author: scmd team
description: Template description
tags:
  - tag1
  - tag2
compatible_commands:
  - command1
  - command2
system_prompt: |
  System prompt defining AI behavior and expertise
user_prompt_template: |
  User prompt with {{.Variables}}
variables:
  - name: VarName
    description: Variable description
    required: true
    default: default value
output:
  format: markdown
  sections:
    - title: Section Title
      required: true
recommended_models:
  - gpt-4
  - claude-3
  - qwen2.5-7b
examples:
  - description: Example description
    command: example command
```

### Template Requirements

1. **System Prompt**
   - Define expertise and role clearly
   - Set expectations for output quality
   - Include relevant guidelines
   - Keep focused on the task

2. **User Prompt**
   - Use clear variable substitution
   - Structure the request logically
   - Include conditional sections with {{if}}
   - Specify output requirements

3. **Variables**
   - Define all variables used
   - Mark required vs optional
   - Provide sensible defaults
   - Include clear descriptions

4. **Output**
   - Specify format (markdown, json, etc.)
   - Define required sections
   - Be consistent with similar templates

5. **Model Recommendations**
   - Test with recommended models
   - Include at least one local model option
   - Consider model strengths

### Template Best Practices

- Keep prompts concise but complete
- Use examples in prompts when helpful
- Handle optional variables gracefully
- Consider token limits for different models
- Test with multiple AI models
- Include clear output structure

## Testing Requirements

Before submitting a PR, test your contribution:

### For Commands

1. **Syntax Validation**
   ```bash
   scmd validate commands/category/command-name.yaml
   ```

2. **Manual Testing**
   ```bash
   # Test basic usage
   scmd command-name test-input

   # Test with stdin
   echo "test" | scmd command-name

   # Test flags
   scmd command-name --flag value
   ```

3. **Model Testing**
   - Test with at least 2 different models
   - Verify output quality and format
   - Check for errors or unexpected behavior

### For Templates

1. **Syntax Validation**
   ```bash
   scmd validate templates/template-name.yaml
   ```

2. **Variable Testing**
   - Verify all variables are defined
   - Test with required variables only
   - Test with optional variables
   - Check default values work

3. **Output Testing**
   - Verify output format is correct
   - Check all required sections appear
   - Test with different inputs

## Pull Request Process

1. **Fork the Repository**
   ```bash
   git clone https://github.com/scmd/commands.git
   cd commands
   git checkout -b feature/your-feature-name
   ```

2. **Make Your Changes**
   - Add or modify commands/templates
   - Update scmd-repo.yaml if adding new files
   - Follow the style guide
   - Test thoroughly

3. **Commit Your Changes**
   ```bash
   git add .
   git commit -m "feat: add command-name command"
   ```

   Use conventional commits:
   - `feat:` - New feature
   - `fix:` - Bug fix
   - `docs:` - Documentation
   - `refactor:` - Code refactoring
   - `test:` - Testing
   - `chore:` - Maintenance

4. **Push and Create PR**
   ```bash
   git push origin feature/your-feature-name
   ```

   Then create a Pull Request on GitHub.

5. **PR Description**
   - Describe what your PR does
   - List any breaking changes
   - Include testing results
   - Reference related issues

6. **Review Process**
   - Maintainers will review your PR
   - Address feedback and comments
   - Make requested changes
   - PR will be merged when approved

### PR Checklist

- [ ] Command/template follows structure guidelines
- [ ] YAML syntax is valid
- [ ] Tested with multiple models
- [ ] Examples are clear and working
- [ ] Documentation is updated
- [ ] scmd-repo.yaml is updated if needed
- [ ] Commit messages follow conventional commits
- [ ] No sensitive information included

## Style Guide

### YAML Style

```yaml
# Use 2 spaces for indentation
name: example-command
version: 1.0.0

# Use | for multi-line strings
description: |
  This is a multi-line
  description

# Use quotes for strings with special characters
pattern: "{{.Variable}}"

# Use arrays for lists
tags:
  - tag1
  - tag2
```

### Prompt Writing

- Use clear, imperative language
- Break complex tasks into numbered steps
- Include context when needed
- Specify output format explicitly
- Handle edge cases
- Be consistent with existing prompts

### Documentation

- Write in clear, simple English
- Use code blocks for commands
- Include examples liberally
- Link to related documentation
- Keep formatting consistent

## Getting Help

If you need help with your contribution:

1. **Check Documentation**
   - [REPO_STRUCTURE.md](REPO_STRUCTURE.md) - Repository structure
   - [README.md](README.md) - General usage
   - Existing commands - See examples

2. **Ask Questions**
   - Open a Discussion on GitHub
   - Comment on related issues
   - Ask in PR comments

3. **Report Issues**
   - Use GitHub Issues
   - Provide clear reproduction steps
   - Include error messages
   - Share your environment details

## Recognition

Contributors are recognized in several ways:

- Listed in command/template author field
- Mentioned in release notes
- Added to contributors list
- Community recognition

Thank you for contributing to scmd! Your efforts help make AI more accessible to developers everywhere.
