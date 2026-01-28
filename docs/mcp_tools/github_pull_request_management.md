# GitHub Pull Request Management Tools

I use these tools for creating, managing, and reviewing pull requests programmatically. They're essential for automating code review workflows and managing collaborative development.

## Core PR Operations

### `github_pull_request_write` (Create)

**What it does:** Creates new pull requests in GitHub repositories

**When I use it:**
- Automating PR creation from feature branches
- Creating standardized PRs with templates
- Managing bulk PR operations for releases
- Integrating with CI/CD pipelines

**Parameters I work with:**
- `owner`: Repository owner
- `repo`: Repository name
- `title`: PR title
- `head`: Source branch (feature branch)
- `base`: Target branch (usually main)
- `body`: PR description
- `draft`: Create as draft PR

**My typical workflow:**
```python
# Create a feature PR
github_pull_request_write(
    method="create",
    owner="my-username",
    repo="my-project",
    title="Add user authentication feature",
    head="feature/user-auth",
    base="main",
    body="""## Feature Description
This PR adds user authentication using JWT tokens.

## Changes Made
- Added authentication middleware
- Created login/logout endpoints
- Updated user model
- Added authentication tests

## Testing
- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manual testing completed

## Checklist
- [ ] Code reviewed
- [ ] Documentation updated
- [ ] Tests added/updated
- [ ] Breaking changes documented""",
    draft=False
)
```

### `github_pull_request_read`

**What it does:** Retrieves detailed information about pull requests

**When I use it:**
- Getting PR details for review
- Analyzing PR changes and discussions
- Understanding PR status and reviews
- Building PR dashboards and metrics

**Read operations I use:**
- `get`: Basic PR information
- `get_diff`: PR code changes
- `get_files`: Changed files list
- `get_reviews`: Review comments and feedback
- `get_status`: CI/CD status and checks
- `get_comments`: PR comments and discussions

### `github_list_pull_requests`

**What it does:** Lists pull requests with filtering and sorting

**When I use it:**
- Reviewing open PRs for a repository
- Finding PRs by state, author, or labels
- Tracking team development progress
- Managing PR review workflows

**Filtering I commonly use:**
- By state: `open`, `closed`, `all`
- By base branch: Target branch
- By head branch: Source branch
- By author: PR creator
- By labels: PR categorization

## PR Review and Collaboration

### `github_pull_request_review_write`

**What it does:** Creates and submits pull request reviews

**When I use it:**
- Automating initial review assignments
- Adding structured feedback
- Approving or requesting changes
- Managing review workflows

**Review operations I use:**
- `create`: Create pending review with comments
- `submit_pending`: Submit review with decision
- `delete_pending`: Remove draft review

**Review types:**
- `APPROVE`: Approve the PR
- `REQUEST_CHANGES`: Request modifications
- `COMMENT`: General feedback without approval

### `github_add_comment_to_pending_review`

**What it does:** Adds line-specific comments to pending reviews

**When I use it:**
- Providing detailed code feedback
- Highlighting specific code sections
- Adding context to review comments
- Building comprehensive review discussions

### `github_request_copilot_review`

**What it does:** Requests automated code review from Copilot

**When I use it:**
- Getting AI-powered code analysis
- Identifying potential issues
- Receiving optimization suggestions
- Supplementing human code reviews

**What Copilot provides:**
- Code quality analysis
- Security vulnerability detection
- Performance optimization suggestions
- Best practice recommendations

## PR Management Actions

### `github_update_pull_request`

**What it does:** Updates existing pull request properties

**When I use it:**
- Changing PR title or description
- Adding or removing reviewers
- Marking PR as draft or ready
- Updating PR state

### `github_merge_pull_request`

**What it does:** Merges pull requests into target branch

**When I use it:**
- Automating merge after approval
- Managing release workflows
- Implementing fast-forward merges
- Squashing feature branches

**Merge methods I use:**
- `merge`: Standard merge commit
- `squash`: Squash commits into one
- `rebase`: Rebase feature branch

### `github_update_pull_request_branch`

**What it does:** Updates PR branch with latest changes from base branch

**When I use it:**
- Resolving merge conflicts
- Keeping feature branches up to date
- Preparing for merge
- Maintaining clean commit history

## Common Use Cases

### Feature Development Workflow
1. **Create feature branch** → Repository management tools
2. **Implement changes** → Development workflow
3. **Create PR** → Pull request creation
4. **Request reviews** → Review management
5. **Address feedback** → Update and iterate
6. **Merge when ready** → Pull request merging

### Code Review Automation
1. **Auto-assign reviewers** based on code changes
2. **Add structured feedback** using templates
3. **Request Copilot review** for additional analysis
4. **Track review status** and completion
5. **Merge approved changes** automatically

### Release Management
1. **Create release branches** from main
2. **Open PRs for release** with version updates
3. **Manage release reviews** and approvals
4. **Coordinate merging** at release time
5. **Create release tags** after merge

## Best Practices I Follow

### PR Creation
1. **Use descriptive titles** that summarize the change
2. **Provide comprehensive descriptions** with context
3. **Link related issues** for better tracking
4. **Add relevant labels** for categorization
5. **Keep PRs focused** on single features or fixes

### Review Management
1. **Request reviews early** in the process
2. **Add constructive comments** with specific suggestions
3. **Use review templates** for consistency
4. **Respond to feedback** promptly and professionally
5. **Document decisions** for future reference

### Automation Strategies
1. **Set up auto-reviewers** based on file changes
2. **Use PR templates** for consistent information
3. **Implement status checks** for quality gates
4. **Automate merge processes** when appropriate
5. **Track metrics** for process improvement

## Integration Patterns

### With Other GitHub Tools
- **Repository tools** for branch and commit context
- **Issue tools** for tracking PR-related issues
- **File tools** for understanding changed code
- **Search tools** for finding related PRs and discussions

### CI/CD Integration
1. **Trigger builds** on PR creation
2. **Run tests** automatically
3. **Check code quality** and security
4. **Update PR status** based on results
5. **Merge when all checks pass**

## Troubleshooting

### Common Issues

#### Merge Conflicts
- **Problem:** PR cannot be merged due to conflicts
- **Solution:** Use `update_pull_request_branch` to resolve
- **Workaround:** Manual conflict resolution required

#### Review Assignment
- **Problem:** Reviewers not assigned automatically
- **Solution:** Check repository review settings
- **Workaround:** Manual reviewer assignment

#### Large PRs
- **Problem:** PR too large for effective review
- **Solution:** Break into smaller, focused PRs
- **Workaround:** Request focused review of specific files

#### Status Checks Failing
- **Problem:** CI/CD checks preventing merge
- **Solution:** Fix failing tests and checks
- **Workaround:** Override if appropriate with justification

---

**My Personal Notes:**

- I automate PR creation for consistent process adherence
- Copilot reviews provide valuable additional insights
- Structured review templates improve feedback quality
- Regular PR maintenance prevents accumulation of conflicts

**Last updated:** November 4, 2025
