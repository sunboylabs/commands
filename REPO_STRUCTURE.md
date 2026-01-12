# SCMD Repository Structure

This document explains the structure and organization of the scmd commands repository.

## Table of Contents

- [Directory Layout](#directory-layout)
- [File Naming Conventions](#file-naming-conventions)
- [Manifest Format](#manifest-format)
- [Command Specification](#command-specification)
- [Template Specification](#template-specification)
- [Variable Mapping](#variable-mapping)
- [Best Practices](#best-practices)

## Directory Layout

```
scmd-commands-repo/
├── scmd-repo.yaml           # Repository manifest
├── README.md                # Repository documentation
├── CONTRIBUTING.md          # Contribution guidelines
├── REPO_STRUCTURE.md        # This file
├── LICENSE                  # MIT License
├── commands/                # Command definitions
│   ├── git/                # Git workflow commands
│   │   ├── commit-conventional.yaml
│   │   ├── commit-fix.yaml
│   │   └── ...
│   ├── code/               # Code analysis commands
│   │   ├── security-review.yaml
│   │   ├── refactor-suggest.yaml
│   │   └── ...
│   ├── devops/             # DevOps commands
│   │   ├── docker-optimize.yaml
│   │   ├── k8s-manifest.yaml
│   │   └── ...
│   ├── docs/               # Documentation commands
│   ├── debug/              # Debugging commands
│   ├── data/               # Data processing commands
│   ├── security/           # Security commands
│   └── shell/              # Shell utility commands
└── templates/              # Reusable templates
    ├── git-conventional.yaml
    ├── security-owasp.yaml
    ├── performance-analysis.yaml
    └── ...
```

## File Naming Conventions

### Commands

- **Format**: `command-name.yaml`
- **Style**: lowercase with hyphens (kebab-case)
- **Examples**:
  - `commit-conventional.yaml`
  - `docker-optimize.yaml`
  - `error-explain.yaml`

### Templates

- **Format**: `template-name.yaml`
- **Style**: lowercase with hyphens (kebab-case)
- **Examples**:
  - `git-conventional.yaml`
  - `security-owasp.yaml`
  - `beginner-explain.yaml`

### Categories

- **Format**: `category/`
- **Style**: lowercase, single word or common abbreviation
- **Standard Categories**:
  - `git/` - Git operations
  - `code/` - Code analysis
  - `devops/` - DevOps and infrastructure
  - `docs/` - Documentation
  - `debug/` - Debugging
  - `data/` - Data processing
  - `security/` - Security
  - `shell/` - Shell utilities

## Manifest Format

The `scmd-repo.yaml` file is the repository manifest that defines metadata and lists all commands and templates.

### Structure

```yaml
name: repository-name
version: 1.0.0
description: Repository description
homepage: https://example.com
repository: https://github.com/user/repo.git
author: Author name
license: MIT

commands:
  - path: commands/category/command1.yaml
  - path: commands/category/command2.yaml

templates:
  - path: templates/template1.yaml
  - path: templates/template2.yaml
```

### Fields

- **name** (required): Repository identifier
- **version** (required): Semantic version (e.g., 1.0.0)
- **description** (required): Brief description of repository
- **homepage** (optional): Repository homepage URL
- **repository** (optional): Git repository URL
- **author** (required): Author or organization name
- **license** (required): License type
- **commands** (required): List of command file paths
- **templates** (optional): List of template file paths

## Command Specification

Commands define specific tasks that users can execute with scmd.

### Basic Structure

```yaml
name: command-name
version: 1.0.0
description: Command description
category: category-name
author: author-name
license: MIT

template:
  name: template-name
  variables:
    Variable1: "{{.stdin}}"
    Variable2: "{{.arg}}"
    Variable3: "{{.flag}}"

args:
  - name: arg-name
    description: Argument description
    required: false

flags:
  - name: flag-name
    description: Flag description
    required: false

examples:
  - "example command usage"
```

### Field Descriptions

#### Metadata Fields

- **name** (required): Command name (kebab-case, no spaces)
- **version** (required): Command version (semantic versioning)
- **description** (required): Clear description of command purpose
- **category** (required): Category name (must match directory)
- **author** (required): Author or organization
- **license** (required): License type

#### Template Section

- **name** (required): Template to use
- **variables** (required): Map command inputs to template variables

Variable mapping syntax:
- `{{.stdin}}` - Input from stdin (pipe)
- `{{.args.argname}}` - Input from positional argument
- `{{.flags.flagname}}` - Input from flag

#### Args Section

Defines positional arguments:

```yaml
args:
  - name: input
    description: Input to process
    required: false
    default: ""
```

- **name** (required): Argument name
- **description** (required): Clear description
- **required** (optional): Whether argument is required (default: false)
- **default** (optional): Default value

#### Flags Section

Defines optional flags:

```yaml
flags:
  - name: output-format
    description: Output format (json, yaml, text)
    required: false
    default: "text"
```

- **name** (required): Flag name (without dashes)
- **description** (required): Clear description
- **required** (optional): Whether flag is required (default: false)
- **default** (optional): Default value

#### Examples Section

Provide usage examples:

```yaml
examples:
  - "git diff | scmd commit-conventional"
  - "scmd commit-conventional 'added auth'"
  - "scmd commit-conventional --type feat"
```

- Use realistic examples
- Show different usage patterns
- Include pipe examples where relevant
- Demonstrate flags and arguments

### Complete Example

```yaml
name: security-review
version: 1.0.0
description: Perform security review of code with OWASP focus
category: security
author: scmd team
license: MIT

template:
  name: security-owasp
  variables:
    Code: "{{.stdin}}"
    Language: "{{.flags.language}}"
    Context: "{{.flags.context}}"

args:
  - name: file
    description: File to review
    required: false

flags:
  - name: language
    description: Programming language
    required: false
  - name: context
    description: Additional context
    required: false

examples:
  - "cat login.js | scmd security-review"
  - "scmd security-review auth.py"
  - "scmd security-review --language go --context 'REST API'"
```

## Template Specification

Templates define reusable prompt patterns that commands can use.

### Structure

```yaml
name: template-name
version: "1.0"
author: author-name
description: Template description
tags:
  - tag1
  - tag2
compatible_commands:
  - command1
  - command2
system_prompt: |
  System prompt text defining AI behavior
user_prompt_template: |
  User prompt with {{.Variable}} substitution
variables:
  - name: Variable1
    description: Variable description
    required: true
    default: default-value
output:
  format: markdown
  sections:
    - title: Section Title
      required: true
recommended_models:
  - gpt-4
  - claude-3
examples:
  - description: Example description
    command: example usage
```

### Field Descriptions

#### Metadata

- **name** (required): Template identifier
- **version** (required): Template version
- **author** (required): Template author
- **description** (required): What the template does
- **tags** (optional): Searchable tags
- **compatible_commands** (optional): Commands that use this template

#### System Prompt

Defines the AI's role and behavior:

```yaml
system_prompt: |
  You are an expert in X.
  Focus on Y and provide Z.
  Use clear language and concrete examples.
```

Best practices:
- Define expertise clearly
- Set output expectations
- Include relevant guidelines
- Keep focused on task

#### User Prompt Template

The actual prompt sent to the AI:

```yaml
user_prompt_template: |
  Analyze the following {{.Language}} code:

  ```{{.Language}}
  {{.Code}}
  ```

  {{if .Context}}
  Context: {{.Context}}
  {{end}}

  Provide:
  1. Analysis
  2. Recommendations
  3. Examples
```

Features:
- **Variable substitution**: `{{.Variable}}`
- **Conditionals**: `{{if .Var}}...{{end}}`
- **Equality check**: `{{if eq .Var "value"}}...{{end}}`
- **Code blocks**: Use triple backticks with language

#### Variables

Define all template variables:

```yaml
variables:
  - name: Code
    description: Code to analyze
    required: true
  - name: Language
    description: Programming language
    required: false
    default: auto-detect
  - name: Context
    description: Additional context
    required: false
```

- **name** (required): Variable name (PascalCase)
- **description** (required): What the variable is for
- **required** (required): Whether variable must be provided
- **default** (optional): Default value if not provided

#### Output Configuration

Specify output format and structure:

```yaml
output:
  format: markdown
  sections:
    - title: Analysis
      required: true
    - title: Recommendations
      required: true
    - title: Examples
      required: false
```

- **format**: Output format (markdown, json, yaml, text)
- **sections**: Expected output sections
  - **title**: Section heading
  - **required**: Whether section must be included

#### Recommended Models

List models tested with this template:

```yaml
recommended_models:
  - gpt-4
  - claude-3
  - qwen2.5-7b
```

Include:
- At least one cloud model
- At least one local model option
- Models you've tested

#### Examples

Show how to use the template:

```yaml
examples:
  - description: Basic usage
    command: cat file.js | scmd review --template template-name
  - description: With options
    command: scmd review --template template-name --context 'React app'
```

### Complete Template Example

```yaml
name: security-owasp
version: "1.0"
author: scmd team
description: Security review with OWASP Top 10 focus
tags:
  - security
  - owasp
  - review
compatible_commands:
  - review
  - security-review
system_prompt: |
  You are a security expert specializing in application security.
  Focus on OWASP Top 10 vulnerabilities and provide actionable remediation.
  Use clear severity ratings: Critical, High, Medium, Low.
user_prompt_template: |
  Review the following {{.Language}} code for security issues:

  ```{{.Language}}
  {{.Code}}
  ```

  {{if .Context}}
  Additional context: {{.Context}}
  {{end}}

  Focus on OWASP Top 10:
  1. Injection attacks
  2. Broken authentication
  3. Sensitive data exposure
  4. XML external entities (XXE)
  5. Broken access control
  6. Security misconfiguration
  7. Cross-site scripting (XSS)
  8. Insecure deserialization
  9. Components with known vulnerabilities
  10. Insufficient logging & monitoring

  Provide:
  - Severity rating for each issue
  - Specific vulnerabilities found
  - Remediation steps with code examples
  - Risk assessment
variables:
  - name: Language
    description: Programming language
    required: false
    default: auto-detect
  - name: Code
    description: Code to review
    required: true
  - name: Context
    description: Additional context
    required: false
output:
  format: markdown
  sections:
    - title: Security Assessment
      required: true
    - title: Vulnerabilities Found
      required: true
    - title: Recommendations
      required: true
recommended_models:
  - gpt-4
  - claude-3
  - qwen2.5-7b
examples:
  - description: Review file
    command: cat auth.js | scmd review --template security-owasp
  - description: Review with context
    command: scmd review login.py --template security-owasp --context 'Flask JWT auth'
```

## Variable Mapping

Understanding how data flows from command to template:

### Flow Diagram

```
User Input → Command (args/flags) → Template Variables → AI Prompt
```

### Mapping Examples

#### Example 1: Stdin to Template

Command:
```yaml
template:
  name: code-review
  variables:
    Code: "{{.stdin}}"
```

Usage:
```bash
cat file.js | scmd review
```

Flow: `file.js content` → `stdin` → `Code variable` → Template

#### Example 2: Argument to Template

Command:
```yaml
args:
  - name: file
    description: File to process
template:
  variables:
    Code: "{{.args.file}}"
```

Usage:
```bash
scmd review main.py
```

Flow: `main.py` → `file argument` → `Code variable` → Template

#### Example 3: Flag to Template

Command:
```yaml
flags:
  - name: language
    description: Programming language
template:
  variables:
    Language: "{{.flags.language}}"
```

Usage:
```bash
scmd review --language python
```

Flow: `python` → `language flag` → `Language variable` → Template

#### Example 4: Multiple Sources

Command:
```yaml
args:
  - name: input
flags:
  - name: format
  - name: context
template:
  variables:
    Code: "{{.args.input}}"
    Format: "{{.flags.format}}"
    Context: "{{.flags.context}}"
```

Usage:
```bash
scmd process code.go --format json --context "microservice"
```

Flow:
- `code.go` → `input arg` → `Code`
- `json` → `format flag` → `Format`
- `microservice` → `context flag` → `Context`

### Variable Precedence

When multiple sources could provide a variable:

1. **Stdin** (highest priority)
2. **Positional arguments**
3. **Flags**
4. **Defaults** (lowest priority)

### Special Variables

- **{{.stdin}}** - Input piped to command
- **{{.args.name}}** - Positional argument by name
- **{{.flags.name}}** - Flag value by name
- **{{.env.VAR}}** - Environment variable (if supported)

## Best Practices

### Command Design

1. **Single Responsibility**
   - Each command should do one thing well
   - Don't combine unrelated functionality
   - Keep commands focused and composable

2. **Intuitive Naming**
   - Use clear, descriptive names
   - Follow existing naming patterns
   - Consider common conventions

3. **Good Defaults**
   - Make common use cases simple
   - Provide sensible defaults
   - Require flags only when necessary

4. **Comprehensive Examples**
   - Show basic usage
   - Demonstrate advanced features
   - Include pipe examples
   - Cover edge cases

### Template Design

1. **Clear Prompts**
   - Be specific about what you want
   - Structure requests logically
   - Include examples when helpful
   - Handle optional variables gracefully

2. **Reusability**
   - Design for multiple use cases
   - Use variables for flexibility
   - Support optional parameters
   - Consider different contexts

3. **Model Compatibility**
   - Test with multiple models
   - Avoid model-specific features
   - Consider token limits
   - Provide alternatives

4. **Output Structure**
   - Define clear sections
   - Use consistent formatting
   - Make parsing easier
   - Support different formats

### Organization

1. **Logical Categories**
   - Group related commands
   - Keep categories focused
   - Balance category sizes
   - Consider user mental models

2. **Consistent Structure**
   - Follow established patterns
   - Use similar naming schemes
   - Maintain style consistency
   - Document deviations

3. **Documentation**
   - Document all fields
   - Explain complex logic
   - Provide context
   - Include examples

### Maintenance

1. **Versioning**
   - Use semantic versioning
   - Update version on changes
   - Document breaking changes
   - Maintain compatibility when possible

2. **Testing**
   - Test with multiple models
   - Verify all examples work
   - Check edge cases
   - Validate YAML syntax

3. **Evolution**
   - Gather user feedback
   - Improve based on usage
   - Keep up with AI capabilities
   - Deprecate carefully

## Additional Resources

- [CONTRIBUTING.md](CONTRIBUTING.md) - How to contribute
- [README.md](README.md) - Repository overview
- [scmd Documentation](https://scmd.dev/docs) - Main project docs
- [Examples](commands/) - Browse existing commands

---

This structure guide is maintained by the scmd team. For questions or suggestions, please open an issue or discussion on GitHub.
