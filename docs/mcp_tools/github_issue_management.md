# GitHub Issue Management Tools

I use these tools for creating, managing, and tracking GitHub issues programmatically. They're perfect for automating issue workflows, managing project tracking, and coordinating team efforts.

## Core Issue Operations

### `github_issue_write`

**What it does:** Creates new issues or updates existing issues in GitHub repositories

**When I use it:**
- Automating issue creation from monitoring systems
- Creating standardized issue templates
- Managing bulk issue operations
- Integrating with external project management tools

**Creation parameters I work with:**
- `owner`: Repository owner (username or organization)
- `repo`: Repository name
- `title`: Issue title
- `body`: Issue description and content
- `labels`: Issue labels for categorization
- `assignees`: Users to assign the issue to

**My typical workflow:**
```python
# Create a bug report issue
github_issue_write(
    method="create",
    owner="my-username",
    repo="my-project",
    title="Bug: Login fails with special characters",
    body="""## Bug Description
Login fails when username contains special characters like @ or #

## Steps to Reproduce
1. Go to login page
2. Enter username with @ symbol
3. Enter valid password
4. Click login

## Expected Behavior
Should accept any valid username

## Actual Behavior
Error message displayed

## Environment
- Browser: Chrome 119
- OS: Windows 11""",
    labels=["bug", "priority-high", "auth"]
)
```

### `github_issue_read`

**What it does:** Retrieves detailed information about specific issues

**When I use it:**
- Analyzing issue details and context
- Getting issue comments and discussions
- Understanding issue history and state changes
- Building issue tracking dashboards

**Read operations I use:**
- `get`: Basic issue information
- `get_comments`: Issue comments and discussions
- `get_sub_issues`: Hierarchical issue relationships
- `get_labels`: Issue labels and categorization

### `github_list_issues`

**What it does:** Lists issues in a repository with filtering and pagination

**When I use it:**
- Project status tracking
- Finding issues by labels or assignees
- Reviewing recent issue activity
- Building issue reports and metrics

**Filtering I commonly use:**
- By state: `open`, `closed`, `all`
- By labels: Specific label names
- By assignee: Assigned user
- By creator: Issue author
- By date: Recent issues or since specific date

**Example usage:**
```python
# List open bug issues
github_list_issues(
    owner="my-username",
    repo="my-project",
    state="open",
    labels=["bug"]
)

# List issues assigned to me
github_list_issues(
    owner="my-username", 
    repo="my-project",
    assignee="my-username"
)

# List recent issues
github_list_issues(
    owner="my-username",
    repo="my-project",
    since="2025-11-01T00:00:00Z"
)
```

## Issue Management Features

### `github_add_issue_comment`

**What it does:** Adds comments to existing issues

**When I use it:**
- Automated issue updates and status changes
- Adding progress updates to issues
- Creating discussion threads
- Implementing bot responses and automated replies

### `github_assign_copilot_to_issue`

**What it does:** Assigns Copilot to resolve specific issues

**When I use it:**
- Automating issue resolution with AI assistance
- Getting help with complex technical issues
- Generating code fixes and solutions
- Creating pull requests to resolve issues

**How it works:**
- Copilot analyzes the issue
- Generates potential solutions
- Creates code changes if appropriate
- Submits pull requests for review

### `github_sub_issue_write`

**What it does:** Manages hierarchical issue relationships

**When I use it:**
- Breaking down large issues into subtasks
- Organizing related issues
- Creating dependency relationships
- Managing complex project structures

**Operations I use:**
- `add`: Add a sub-issue to a parent issue
- `remove`: Remove sub-issue from parent
- `reprioritize`: Change order of sub-issues

## Issue Organization

### `github_list_issue_types`

**What it does:** Lists supported issue types for organizations

**When I use it:**
- Understanding available issue templates
- Creating standardized issue workflows
- Implementing proper issue categorization
- Following organization guidelines

## Common Use Cases

### Automated Issue Creation
1. **Monitoring system detects error** → Creates issue automatically
2. **CI/CD pipeline failure** → Creates issue with build details
3. **Performance monitoring alerts** → Creates performance issues
4. **User feedback integration** → Creates feature requests

### Project Management Integration
1. **Sprint planning** → Generate issues from requirements
2. **Bug triage** → Categorize and prioritize issues
3. **Progress tracking** → Update issue status automatically
4. **Release preparation** → Track and resolve blocking issues

### Team Collaboration
1. **Automated assignment** → Route issues to appropriate team members
2. **Status updates** → Add comments with progress information
3. **Escalation workflows** → Handle issues that need attention
4. **Documentation linking** → Reference related documentation

## Best Practices I Follow

### Issue Creation
1. **Use descriptive titles** that summarize the issue clearly
2. **Provide detailed descriptions** with steps to reproduce
3. **Include relevant labels** for categorization and filtering
4. **Assign appropriate owners** for accountability
5. **Link related issues** for better context

### Issue Management
1. **Regular status updates** keep stakeholders informed
2. **Consistent labeling** improves discoverability
3. **Timely assignment** ensures issues get attention
4. **Clear resolution criteria** help with closure decisions
5. **Documentation links** provide additional context

### Automation Strategies
1. **Monitor key systems** for automatic issue creation
2. **Use templates** for consistent issue format
3. **Implement routing rules** for proper assignment
4. **Set up notifications** for important updates
5. **Track metrics** for process improvement

## Integration Patterns

### With Other GitHub Tools
- **Repository tools** for issue context and related files
- **Pull request tools** for issues that become code changes
- **Release tools** for tracking issue resolution across versions
- **Search tools** for finding related issues and discussions

### External Integration
- **Project management tools** for workflow synchronization
- **Monitoring systems** for automatic issue creation
- **Communication platforms** for team notifications
- **Documentation systems** for linking to related materials

## Troubleshooting

### Common Issues

#### Permission Errors
- **Problem:** Cannot create or modify issues
- **Solution:** Check repository permissions and access rights
- **Workaround:** Use personal access token with proper scopes

#### Rate Limiting
- **Problem:** Too many API requests
- **Solution:** Implement request throttling and batching
- **Workaround:** Use conditional requests and caching

#### Issue Not Found
- **Problem:** Reference to non-existent issue
- **Solution:** Verify issue number and repository
- **Workaround:** Use search to find issues by title or description

#### Template Issues
- **Problem:** Issue doesn't follow expected format
- **Solution:** Check organization issue templates
- **Workaround:** Use manual creation with proper formatting

---

**My Personal Notes:**

- I use issue automation extensively for project management
- Consistent labeling saves time when filtering and reporting
- Issue templates help maintain quality and consistency
- Copilot integration is valuable for technical issues

**Last updated:** November 4, 2025
