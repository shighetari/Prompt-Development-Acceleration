# GitHub Repository Management Tools

I use these tools daily for managing GitHub repositories. They're perfect for setting up new projects, managing branches, and handling repository operations without leaving my development environment.

## Core Repository Operations

### `github_create_repository`

**What it does:** Creates a new repository on GitHub

**When I use it:**

- Setting up new projects with proper structure
- Creating organization repositories
- Initializing repos with README for consistency

**My typical workflow:**

```python
# I create repos with proper setup for project management
github_create_repository(
    name="my-new-project",
    description="A Python project for data analysis",
    private=True,  # For internal projects
    auto_init=True  # Initialize with README
)
```

**Limitations I've noticed:**

- Cannot transfer ownership (security feature)
- Limited to authenticated user's permissions
- No bulk creation capabilities

### `github_fork_repository`

**What it does:** Forks existing repositories to my account or organization

**When I use it:**

- Contributing to open source projects
- Creating personal copies for experimentation
- Setting up team forks for collaboration

**Best practices I follow:**

- Always fork with clear naming convention
- Document the purpose of each fork
- Keep forks up to date with upstream

### `github_list_branches`

**What it does:** Lists all branches in a repository

**When I use it:**

- Checking repository structure before creating branches
- Understanding team workflows
- Managing branch naming conventions

**Pro tip:** Combine with semantic_search to find specific branch patterns

## Branch Management

### `github_create_branch`

**What it does:** Creates new branches from source branches

**When I use it:**

- Setting up feature branches
- Creating release branches
- Managing development workflows

**My branch naming convention:**

- `feature/[description]` for new features
- `bugfix/[issue-number]` for bug fixes
- `hotfix/[description]` for urgent fixes
- `release/[version]` for release preparation

## Authentication & User Context

### `github_get_me`

**What it does:** Returns authenticated user's information and permissions

**When I use it:**

- Understanding current permissions
- Checking authentication status
- Planning repository operations based on access level

**What I learn:**

- Available repositories
- Organization memberships
- Public/private repository counts
- Follower/following for networking

## Common Use Cases

### Project Setup Workflow

1. **Check user context** → `github_get_me`
2. **Create repository** → `github_create_repository`
3. **List branches** → `github_list_branches`
4. **Create initial branch** → `github_create_branch`

### Open Source Contribution

1. **Find relevant repository** → `github_search_repositories`
2. **Fork repository** → `github_fork_repository`
3. **Create working branch** → `github_create_branch`
4. **Make changes and PR** → Other tools

### Team Repository Management

1. **List organization repos** → `github_search_repositories`
2. **Check existing branches** → `github_list_branches`
3. **Create feature branches** → `github_create_branch`

## Best Practices I Follow

1. **Always check permissions first** with `github_get_me`
2. **Use descriptive branch names** that follow team conventions
3. **Document fork purposes** in repository descriptions
4. **Keep private repos truly private** for sensitive work
5. **Initialize with README** for better project documentation

## Troubleshooting

### Common Issues I Encounter

#### Permission Denied

- **Problem:** "Permission denied" error
- **Solution:** Check `github_get_me` to understand current access
- **Note:** Often due to organization permissions

#### Repository Already Exists

- **Problem:** "Repository already exists" error
- **Solution:** Use different naming convention
- **Check:** Use `github_search_repositories` to see existing repos

#### Branch Name Conflict

- **Problem:** "Branch name conflict" error
- **Solution:** Use clear naming conventions
- **Check:** List existing branches first

## Integration with Other Tools

- Combine with `github_file_management` for complete repository setup
- Use with `github_search_repositories` for discovery
- Integrate with CI/CD workflows for automation

---

**My Personal Notes:**

- Authentication expires periodically - re-authenticate when needed
- Private repos require proper GitHub credentials
- Rate limits apply to search operations

**Last updated:** November 4, 2025
