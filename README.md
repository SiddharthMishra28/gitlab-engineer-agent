# Universal GitLab AI Agent System

A comprehensive, language-agnostic AI agent system built on OpenCode with GitLab MCP integration for automated code analysis, architecture planning, implementation, testing, and code review across any technology stack.

## Overview

This system provides intelligent AI agents that can work with any codebase regardless of programming language, framework, or architectural pattern. The system consists of:

1. **GitLab Engineer** - Primary agent that orchestrates the entire workflow
2. **GitLab Planner** - Subagent for deep repository analysis and architectural planning
3. **GitLab Reviewer** - Subagent for comprehensive code review and quality assurance

All agents leverage the GitLab MCP server for repository access and operations.

## Key Features

### Universal Language & Framework Support
- Works with any programming language (Go, JavaScript/TypeScript, Python, Rust, Java, C#, PHP, Ruby, Swift, Kotlin, Dart, Scala, Elixir, C/C++, etc.)
- Adapts to any framework (React, Angular, Vue, Django, Flask, Spring, Express, Gin, Laravel, etc.)
- Supports all architectural patterns (monolith, microservices, monorepo, serverless, event-driven, layered, hexagonal, etc.)
- Compatible with any build system (Maven, Gradle, npm/yarn/pnpm, pip/poetry, cargo, make, bazel, cmake, etc.)
- Works with any testing framework (Jest, Mocha, JUnit, pytest, Go test, NUnit, xUnit, PHPUnit, RSpec, etc.)
- Supports any package manager (npm, yarn, pnpm, pip, poetry, cargo, Maven, Gradle, NuGet, Composer, Gem, etc.)

### Enhanced Agent Workflows

#### GitLab Engineer - Analyze, Architect, Plan, Implement, Test, Review (AAPITR) Workflow
1. **ANALYZE**: Understand requests and explore repository structure
2. **ARCHITECT**: Design solution architecture (delegates to Planner for complex changes)
3. **PLAN**: Create detailed implementation plan (delegates to Planner when scope is large)
4. **IMPLEMENT**: Execute plan with precision coding
5. **TEST**: Validate through CI/CD and manual verification
6. **REVIEW**: Conduct code review (delegates to Reviewer) and refine as needed
7. **DEPLOY**: Open Merge Request once all checks pass

#### GitLab Planner - Universal Architecture Analysis
- Deep repository analysis across all technology stacks
- Language and framework detection with version identification
- Architectural pattern recognition (monolith, microservices, serverless, etc.)
- Build system and dependency analysis
- Testing strategy and quality tool identification
- CI/CD pipeline intelligence and impact assessment
- Security and quality pre-checks
- Dependency and impact analysis (blast radius mapping)
- Technology-agnostic ambiguity resolution rules
- Comprehensive plan document generation with universal applicability

#### GitLab Reviewer - Universal Code Review
- Exhaustive, structured code review across all programming languages
- Language-specific best practices and idiom validation
- Framework-aware convention checking
- Cross-paradigm architectural consistency validation
- Technology-stack agnostic security vulnerability detection
- Universal performance anti-pattern identification
- Language-agnostic code quality and maintainability assessment
- Ecosystem-specific testing strategy validation
- DevOps and configuration file best practices verification
- Comprehensive review document with severity-classified findings

## Installation & Setup

### Prerequisites
- Node.js ≥ 18
- OpenCode installed (`npm install -g opencode-ai`)
- GitLab Personal Access Token with `api` + `read_repository` scopes

### Environment Variables
Set these in your shell profile (`~/.bashrc`, `~/.zshrc`) or in a `.env` file:

```bash
# GitLab authentication
export GITLAB_PERSONAL_ACCESS_TOKEN="your_gitlab_pat_here"

# For self-hosted GitLab (omit for gitlab.com):
export GITLAB_API_URL="https://gitlab.mycompany.com/api/v4"

# Default branch name in your repos:
export GITLAB_DEFAULT_BRANCH="main"

# Corporate HTTP proxy (if applicable)
export HTTPS_PROXY="http://username:password@proxy.mycompany.com:8080"
export HTTP_PROXY="http://username:password@proxy.mycompany.com:8080"
export NO_PROXY="localhost,127.0.0.1"

# If your proxy uses an internal CA certificate:
export NODE_EXTRA_CA_CERTS="/path/to/ca-cert.pem"
```

### File Layout
Place files as shown below (relative to your project root):

```
your-project/
├── opencode.json                        ← main configuration
└── .opencode/
    ├── prompts/
    │   ├── gitlab-engineer.txt          ← agent system prompt
    │   ├── gitlab-planner.txt           ← planner subagent prompt
    │   └── gitlab-reviewer.txt          ← reviewer subagent prompt
    └── agents/                          ← optional: override agents here
```

### Installation Steps
1. Copy the configuration files:
   ```bash
   cp opencode.json ./opencode.json
   cp gitlab-engineer.txt ./.opencode/prompts/gitlab-engineer.txt
   cp gitlab-planner.txt ./.opencode/prompts/gitlab-planner.txt
   cp gitlab-reviewer.txt ./.opencode/prompts/gitlab-reviewer.txt
   ```

2. Install GitLab MCP globally (recommended for reproducibility):
   ```bash
   npm install -g @zereight/gitlab-mcp
   ```

3. Update `opencode.json` to use the installed MCP:
   ```json
   "command": ["gitlab-mcp"]
   ```

4. Verify MCP connectivity:
   ```bash
   opencode mcp list
   opencode mcp debug gitlab
   ```

## Agent Configuration

### Customizing Agent Behavior
Each agent's behavior can be customized by modifying their respective prompt files in `.opencode/prompts/`:

- **GitLab Engineer**: `.opencode/prompts/gitlab-engineer.txt`
- **GitLab Planner**: `.opencode/prompts/gitlab-planner.txt`
- **GitLab Reviewer**: `.opencode/prompts/gitlab-reviewer.txt`

### Disabling/Enabling Agents
To temporarily disable the GitLab MCP:
```json
"mcp": {
  "gitlab": {
    "enabled": false
  }
}
```

To disable only the `gitlab-engineer` agent:
```json
"agent": {
  "gitlab-engineer": {
    "disable": true
  }
}
```

## Registering New MCPs and Capabilities

### Adding New MCP Servers
To add additional MCP servers beyond GitLab:

1. Install the MCP package:
   ```bash
   npm install -g @package-name/mcp-server
   ```

2. Add to `opencode.json`:
   ```json
   "mcp": {
     "gitlab": { /* existing config */ },
     "new-mcp": {
       "type": "local",
       "command": ["new-mcp-command"],
       "timeout": 15000,
       "enabled": true,
       "environment": {
         "API_KEY": "{env:API_KEY}",
         "OTHER_CONFIG": "{env:OTHER_CONFIG}"
       }
     }
   }
   ```

### Extending Agent Capabilities
To grant agents access to new MCP tools:

1. In `opencode.json`, under the agent configuration:
   ```json
   "agent": {
     "gitlab-engineer": {
       "tools": {
         "gitlab_*": true,
         "new-mcp_*": true  // Grant access to new MCP tools
       }
     }
   }
   ```

2. Update the agent's prompt to document how to use the new capabilities.

## Configuration Options

### opencode.json Reference
```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "anthropic/claude-sonnet-4-20250514",
  "mcp": {
    "gitlab": {
      "type": "local",
      "command": ["gitlab-mcp"],
      "timeout": 15000,
      "enabled": true,
      "environment": {
        "GITLAB_PERSONAL_ACCESS_TOKEN": "{env:GITLAB_PERSONAL_ACCESS_TOKEN}",
        "GITLAB_API_URL": "{env:GITLAB_API_URL}",
        "GITLAB_DEFAULT_BRANCH": "{env:GITLAB_DEFAULT_BRANCH}",
        "HTTPS_PROXY": "{env:HTTPS_PROXY}",
        "HTTP_PROXY": "{env:HTTP_PROXY}",
        "NO_PROXY": "{env:NO_PROXY}",
        "NODE_EXTRA_CA_CERTS": "{env:NODE_EXTRA_CA_CERTS}"
      }
    }
  },
  "permission": {
    "gitlab_*": "allow",
    "edit": "allow",
    "bash": "ask"
  },
  "agent": {
    "gitlab-engineer": {
      "mode": "primary",
      "model": "anthropic/claude-sonnet-4-20250514",
      "description": "Implements changes on feature branches and opens MRs.",
      "prompt": "{file:./.opencode/prompts/gitlab-engineer.txt}",
      "tools": {
        "gitlab_*": true
      }
    },
    "gitlab-planner": {
      "mode": "subagent",
      "model": "anthropic/claude-sonnet-4-20250514",
      "description": "Senior architect for repository analysis.",
      "prompt": "{file:./.opencode/prompts/gitlab-planner.txt}",
      "tools": {
        "gitlab_*": true,
        "edit": false,
        "write": false,
        "bash": false
      }
    },
    "gitlab-reviewer": {
      "mode": "subagent",
      "model": "anthropic/claude-sonnet-4-20250514",
      "description": "Security and code quality reviewer.",
      "prompt": "{file:./.opencode/prompts/gitlab-reviewer.txt}",
      "tools": {
        "gitlab_*": true,
        "edit": false,
        "write": false,
        "bash": false
      }
    }
  }
}
```

## Usage Examples

### Simple Feature Addition
```
"Add retry logic with exponential back-off to the HTTP client in src/http/client.py. Project: mygroup/backend-service"
```

### Bug Fix
```
"The login endpoint in mygroup/auth-service is returning 500 when the email contains a plus sign. Please investigate and fix it."
```

### Refactoring
```
"Refactor the database connection pool in mygroup/data-service to use the new async context manager pattern. Keep backward compatibility."
```

### Cross-Technology Examples
The system works equally well with:
- **Go microservices**: "Add circuit breaker pattern to user service RPC calls"
- **React frontend**: "Implement optimistic updates for todo list items"
- **Python Django**: "Add PostgreSQL full-text search to blog posts"
- **Java Spring Boot**: "Implement JWT token refresh mechanism"
- **Node.js Express**: "Add rate limiting middleware to API endpoints"
- **Ruby on Rails**: "Implement background job processing with Sidekiq"

## Security & Best Practices

### Security Hardening Checklist
- [ ] PAT scope limited to `api` + `read_repository` — do not use `sudo` scope
- [ ] PAT has an expiry date set (90 days recommended)
- [ ] `opencode.json` committed to git — ensure no literal secrets appear in it
- [ ] `.opencode/prompts/` added to `.gitignore` if prompts contain internal URLs
- [ ] Protected branches configured in GitLab to block direct pushes
- [ ] MR approval rules set so automated MRs still require human approval

### Safety Rules (Non-Negotiable)
- NEVER commit secrets, tokens, or passwords
- NEVER modify `.gitlab-ci.yml` to skip or disable tests
- NEVER push to the default/protected branch directly
- NEVER use `git push --force`
- ALWAYS read a file before editing it
- ALWAYS confirm with the user before creating the MR if the pipeline required more than one retry to pass

## Troubleshooting

### Common Issues
| Symptom | Solution |
|---------|----------|
| `ECONNREFUSED` on `opencode mcp debug gitlab` | Check `HTTPS_PROXY` is exported and correct |
| SSL certificate errors | Set `NODE_EXTRA_CA_CERTS` to your CA bundle path |
| MCP server hangs on startup | Increase `"timeout": 30000` in the `gitlab` MCP block |
| `npx` download fails behind proxy | Pre-install: `npm install -g @zereight/gitlab-mcp` |
| TUI can't connect to local server | Ensure `NO_PROXY=localhost,127.0.0.1` is set |

### Debugging
- Use `opencode mcp list` to see registered MCP servers
- Use `opencode mcp debug gitlab` to test GitLab connectivity
- Check agent logs for detailed execution information
- Verify environment variables are properly set

## Extending the System

### Creating Custom Agents
1. Create a new prompt file in `.opencode/prompts/`
2. Add agent configuration to `opencode.json`
3. Define appropriate tool permissions
4. Document usage in the prompt

### Adding Language-Specific Rules
While the system is designed to be universal, you can enhance agents with language-specific guidance by:
1. Adding language detection logic to prompts
2. Including framework-specific best practices
3. Incorporating ecosystem-specific security guidelines
4. Documenting technology-stack specific patterns

## Contributing
Contributions to enhance the universal capabilities of this system are welcome! Please feel free to:
- Submit improvements to agent prompts
- Suggest enhancements for specific language/framework support
- Report issues or inconsistencies
- Share successful use cases with different technology stacks

## License
This project is licensed under the MIT License - see the LICENSE file for details.

## Acknowledgments
- Built on [OpenCode](https://opencode.ai/)
- Uses [GitLab MCP Server](https://github.com/zereight/gitlab-mcp)
- Inspired by industry-standard software engineering practices