# GitHub Integration Guide

This is my practical guide for integrating GitHub tools into my development workflow. I use these patterns to automate repository management, code operations, and collaboration workflows.

## Quick Start Workflow

### Setting Up a New Project
```python
# 1. Check current authentication
user_info = github_get_me()
print(f"Working as: {user_info['login']}")

# 2. Create repository with proper structure
github_create_repository(
    name="my-new-project",
    description="A Python project for data analysis",
    private=True,
    auto_init=True
)

# 3. Push initial project structure
github_push_files(
    owner="my-username",
    repo="my-new-project",
    branch="main",
    files=[
        {
            "path": "README.md",
            "content": "# My New Project\n\nThis is my new project."
        },
        {
            "path": ".gitignore",
            "content": "__pycache__/\n*.pyc\n.env\n"
        },
        {
            "path": "requirements.txt",
            "content": "requests\npandas\nnumpy\n"
        }
    ],
    message="Initial project setup with README, gitignore, and requirements"
)
```

### Daily GitHub Operations

#### Updating Documentation
```python
# Read current README
readme = github_get_file_contents(
    owner="my-username",
    repo="my-project",
    path="README.md"
)

# Update with new information
updated_readme = readme + "\n\n## Updates\n- Added new feature"
# [Apply the changes]
```

#### Managing Issues
```python
# Create an issue for tracking
github_issue_write(
    method="create",
    owner="my-username",
    repo="my-project",
    title="Bug: Memory leak in data processing",
    body="""## Bug Description
Memory usage increases when processing large datasets

## Steps to Reproduce
1. Load dataset with 1M+ rows
2. Process data
3. Monitor memory usage

## Expected Behavior
Memory usage should remain stable

## Environment
Python 3.9, pandas 1.3.0""",
    labels=["bug", "memory", "high-priority"]
)
```

#### Code Review Process
```python
# Create pull request
pr = github_pull_request_write(
    method="create",
    owner="my-username",
    repo="my-project",
    title="Add user authentication feature",
    head="feature/auth",
    base="main",
    body="""## Feature Description
This PR adds JWT-based user authentication.

## Changes Made
- Added authentication middleware
- Created login/logout endpoints
- Updated user model

## Testing
- [x] Unit tests pass
- [x] Integration tests pass
- [x] Manual testing completed""",
    draft=False
)

# Request review
github_pull_request_update(
    # Add reviewers, etc.
)
```

## Common Workflows

### 1. Feature Development Workflow
```
1. Create feature branch → github_create_branch
2. Implement feature → github_create_or_update_file
3. Create tests → github_create_or_update_file
4. Update documentation → github_create_or_update_file
5. Create PR → github_pull_request_write
6. Review and merge → github_pull_request_review_write + github_merge_pull_request
```

### 2. Bug Fix Workflow
```
1. Create issue → github_issue_write
2. Assign to developer → github_issue_write (update)
3. Create fix branch → github_create_branch
4. Implement fix → github_create_or_update_file
5. Create PR → github_pull_request_write
6. Test and merge → github_pull_request_review_write + github_merge_pull_request
7. Close issue → github_issue_write (update state)
```

### 3. Release Management Workflow
```
1. Update version → github_create_or_update_file
2. Update changelog → github_create_or_update_file
3. Create release branch → github_create_branch
4. Create PR for release → github_pull_request_write
5. Review and merge → github_pull_request_review_write + github_merge_pull_request
6. Create release tag → github_list_tags + manual tag creation
```

## Integration with Other Tools

### GitHub + File Operations
- **Read local code** → analyze and improve
- **Update remote files** with fixes
- **Sync documentation** between local and remote

### GitHub + Development Tools
- **Run tests locally** → create issues for failures
- **Build projects** → update repository status
- **Deploy applications** → create release documentation

### GitHub + AI Development
- **Generate code** → push to repository
- **Create documentation** → update repository docs
- **Build agents** → push agent configurations

## Best Practices I Follow

### Repository Management
1. **Use descriptive names** for repositories and branches
2. **Initialize with README** for better project setup
3. **Set up proper .gitignore** from the start
4. **Use meaningful commit messages** for tracking
5. **Keep private repos truly private** for sensitive work

### Issue Management
1. **Create issues for all work** to track progress
2. **Use consistent labels** for categorization
3. **Provide detailed descriptions** with steps to reproduce
4. **Link related issues** and pull requests
5. **Close issues with meaningful comments**

### Code Review
1. **Keep pull requests focused** on single features/fixes
2. **Provide comprehensive descriptions** with context
3. **Add tests for new functionality**
4. **Update documentation** with changes
5. **Review code before submitting**

## Troubleshooting

### Authentication Issues
```python
# Check current authentication
user_info = github_get_me()
# If this fails, need to re-authenticate
```

### Permission Errors
- Check repository permissions
- Verify branch protection rules
- Ensure proper access to organization repositories

### Rate Limiting
- Use conditional requests when possible
- Implement exponential backoff for retries
- Cache results for repeated operations

### Large File Issues
- GitHub has 100MB file size limit
- Use Git LFS for large files
- Consider splitting large files

---

**My Personal Notes:**

- I use GitHub integration extensively for project management
- Consistent naming conventions save time when searching
- Issue templates help maintain quality and consistency
- The combination of GitHub tools with other MCP tools creates powerful workflows

**Last updated:** November 4, 2025
