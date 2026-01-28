# GitHub File Management Tools

I use these tools for remote file operations on GitHub repositories. They're incredibly useful for managing code, documentation, and files without having to clone repositories locally.

## Core File Operations

### `github_get_file_contents`

**What it does:** Retrieves the contents of any file from a GitHub repository

**When I use it:**
- Reading source code from repositories I don't have locally
- Checking documentation in remote repos
- Analyzing configuration files
- Viewing examples and code samples

**Parameters I work with:**
- `owner`: The GitHub username or organization
- `repo`: The repository name
- `path`: The file path (required)
- `ref`: Optional branch, tag, or commit SHA

**My typical usage pattern:**
```python
# Read a README from a repository
github_get_file_contents(
    owner="microsoft",
    repo="agent-framework", 
    path="README.md"
)

# Read a specific file from a branch
github_get_file_contents(
    owner="openai",
    repo="openai-python",
    path="openai/api_resources/",
    ref="main"
)

# Read from a specific commit
github_get_file_contents(
    owner="facebook",
    repo="react",
    path="src/react.js",
    sha="abc123"
)
```

**Limitations I've noticed:**
- Cannot read files larger than 1MB
- Binary files are returned as base64 encoded
- Requires proper repository access permissions

### `github_create_or_update_file`

**What it does:** Creates new files or updates existing files in GitHub repositories

**When I use it:**
- Updating documentation across multiple repositories
- Creating configuration files
- Automating repository setup
- Making consistent changes to multiple repos

**My workflow process:**
1. Read the current file (if it exists) to understand the context
2. Make changes locally or generate new content
3. Commit with descriptive message
4. Use meaningful commit messages for tracking

**Commit message best practices:**
- "Update README with installation instructions"
- "Add configuration file for development environment"
- "Fix typo in documentation"
- "Update API documentation to v2"

**Example workflow:**
```python
# Create a new configuration file
github_create_or_update_file(
    owner="my-username",
    repo="my-project",
    path="config/development.json",
    content='{"debug": true, "port": 3000}',
    message="Add development configuration file"
)

# Update existing documentation
github_create_or_update_file(
    owner="my-username", 
    repo="my-project",
    path="README.md",
    content="Updated README with new features...",
    message="Update README with new features section"
)
```

### `github_push_files`

**What it does:** Pushes multiple files to a repository in a single commit

**When I use this instead of individual file operations:**
- Setting up new repositories with multiple files
- Making coordinated changes across related files
- Bulk updates to documentation or configuration

**File structure I typically create:**
```
project-root/
├── README.md
├── .gitignore
├── package.json
├── src/
│   └── index.js
└── tests/
    └── test.js
```

**Example usage:**
```python
github_push_files(
    owner="my-username",
    repo="new-project",
    branch="main",
    files=[
        {
            "path": "README.md",
            "content": "# My Project\\n\\nThis is my new project."
        },
        {
            "path": ".gitignore", 
            "content": "node_modules/\\n.env\\n*.log"
        },
        {
            "path": "package.json",
            "content": '{"name": "my-project", "version": "1.0.0"}'
        }
    ],
    message="Initial project setup with README, gitignore, and package.json"
)
```

### `github_delete_file`

**What it does:** Deletes files from GitHub repositories

**When I use it carefully:**
- Cleaning up test files
- Removing deprecated documentation
- Deleting sensitive information (with proper authorization)

**Safety considerations:**
- Always backup important files before deletion
- Use descriptive commit messages explaining why
- Consider moving to archive instead of deleting when possible
- Ensure you have proper permissions

**Example usage:**
```python
github_delete_file(
    owner="my-username",
    repo="my-project", 
    path="temp/test-file.js",
    message="Remove temporary test file"
)
```

## Version History and Tags

### `github_get_commit`

**What it does:** Retrieves detailed information about a specific commit

**When I use it:**
- Understanding what changed in a specific commit
- Debugging issues by examining commit history
- Reviewing team member contributions
- Analyzing project evolution

**Information I get:**
- Commit message and author
- Files changed and statistics
- Full diff of the changes
- Commit timestamp and hash

**Example workflow:**
```python
# Get commit details
github_get_commit(
    owner="facebook",
    repo="react",
    sha="abc123def456"
)

# Get commit with file diffs included
github_get_commit(
    owner="microsoft",
    repo="agent-framework",
    sha="latest-commit-hash",
    include_diff=True
)
```

### `github_list_commits`

**What it does:** Lists commits in a repository or for a specific branch

**When I use it:**
- Understanding recent changes in a repository
- Following development progress
- Finding specific changes or contributors
- Tracking project activity

**Filtering I do:**
- By author: `author="username"`
- By branch: specific branch commits
- By date range: recent activity
- By commit message: searching for specific changes

### `github_list_tags`

**What it does:** Lists all tags in a repository

**When I use it:**
- Understanding version releases
- Finding specific versions for testing
- Managing release workflows
- Following semantic versioning

**Tag naming conventions I follow:**
- `v1.0.0` for version releases
- `release-1.2.3` for release branches
- `hotfix-critical` for urgent fixes
- `feature-new-api` for feature development

### `github_get_tag`

**What it does:** Retrieves detailed information about a specific tag

**When I use it:**
- Understanding what's in a specific release
- Comparing versions
- Finding specific features or fixes
- Managing deployment workflows

## Common Use Cases

### Documentation Updates
1. **Find outdated documentation** using search tools
2. **Read current files** to understand context
3. **Update content** with current information
4. **Commit changes** with descriptive messages
5. **Review changes** to ensure accuracy

### Repository Setup
1. **Create new repository** using repository management tools
2. **Push initial files** using `github_push_files`
3. **Set up branch protection** and other settings
4. **Create initial documentation** and README

### Code Management
1. **Read existing code** to understand architecture
2. **Make targeted changes** using `create_or_update_file`
3. **Review changes** before committing
4. **Test changes** in development environment

## Best Practices I Follow

### File Operations
1. **Always read before writing** to understand existing content
2. **Use meaningful commit messages** that explain the change
3. **Test changes thoroughly** before committing
4. **Backup important files** before major changes

### Repository Management
1. **Follow consistent file structures** across projects
2. **Use appropriate file names** and organization
3. **Include documentation** with new files
4. **Keep sensitive information** out of repositories

### Version Control
1. **Tag significant releases** for easy reference
2. **Use semantic versioning** for releases
3. **Review commit history** regularly
4. **Clean up temporary files** after use

## Integration with Other Tools

### Combined Workflows
- **Repository setup** → Repository Management + File Management
- **Documentation updates** → File Management + Search tools
- **Code review** → File Management + Pull Request tools
- **Release management** → File Management + Release Management tools

### Automation Patterns
- **Bulk updates** using `github_push_files`
- **Coordinated changes** across multiple files
- **Automated testing** after file changes
- **Documentation generation** and deployment

## Troubleshooting

### Common Issues

#### File Too Large
- **Problem:** File larger than 1MB
- **Solution:** Use GitHub CLI or split into smaller files
- **Workaround:** Store large files in separate storage

#### Permission Denied
- **Problem:** No write access to repository
- **Solution:** Check authentication and repository permissions
- **Workaround:** Fork repository and create pull request

#### File Not Found
- **Problem:** File path doesn't exist
- **Solution:** Check correct path and file existence
- **Workaround:** Read directory contents to find correct path

#### Invalid Content
- **Problem:** File content format issues
- **Solution:** Ensure proper encoding and formatting
- **Workaround:** Read file first to understand format

---

**My Personal Notes:**

- I always backup important files before major changes
- Descriptive commit messages save time during code review
- The 1MB file size limit is a real constraint for large documentation
- Combining tools makes complex workflows much easier

**Last updated:** November 4, 2025
