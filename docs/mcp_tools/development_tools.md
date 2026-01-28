# Development Tools

I use these tools for development environment management, code analysis, and project setup. They're essential for building and maintaining high-quality software projects.

## Development Environment Tools

### `run_in_terminal`

**What it does:** Executes shell commands in a persistent terminal session

**When I use it:**
- Running development servers
- Executing build commands
- Running tests and linting
- Managing dependencies and packages
- System administration tasks

**Parameters I work with:**
- `command`: Shell command to execute
- `explanation`: Description of what the command does
- `isBackground`: Whether to run in background (default false)

**Common development commands I use:**
```python
# Install dependencies
run_in_terminal(
    command="pip install requests flask",
    explanation="Install Python dependencies",
    isBackground=False
)

# Run development server
run_in_terminal(
    command="python app.py",
    explanation="Start development server",
    isBackground=True
)

# Run tests
run_in_terminal(
    command="python -m pytest tests/",
    explanation="Run test suite",
    isBackground=False
)

# Build project
run_in_terminal(
    command="npm run build",
    explanation="Build project for production",
    isBackground=False
)
```

### `create_and_run_task`

**What it does:** Creates and manages build/run tasks for the workspace

**When I use it:**
- Setting up build processes
- Creating development workflows
- Managing complex command sequences
- Setting up automation tasks

**Task types I create:**
- **Build tasks** for compilation and bundling
- **Run tasks** for starting development servers
- **Test tasks** for running test suites
- **Deploy tasks** for production deployment

**Example task configuration:**
```python
create_and_run_task(
    task={
        "label": "Start Development Server",
        "type": "shell",
        "command": "npm run dev",
        "group": "build",
        "isBackground": True,
        "problemMatcher": ["$node"]
    },
    workspaceFolder="/workspace/my-project"
)
```

### `get_project_setup_info`

**What it does:** Provides comprehensive project setup guidance

**When I use it:**
- Starting new projects from scratch
- Understanding project requirements
- Getting build and run instructions
- Learning about project structures

**Supported project types:**
- **python-script**: Single Python script projects
- **python-project**: Multi-file Python projects
- **mcp-server**: Model Context Protocol servers
- **model-context-protocol-server**: MCP server development
- **vscode-extension**: VS Code extension development
- **next-js**: Next.js web applications
- **vite**: Vite-based frontend projects

**What I get:**
- Package.json configuration
- Build and run commands
- Project structure guidance
- Development workflow tips
- Dependencies and setup steps

## Code Quality and Analysis

### `get_errors`

**What it does:** Detects compile and lint errors in files

**When I use it:**
- **Pre-commit checks** - Before committing code
- **Development feedback** - While coding
- **Code quality assurance** - Regular audits
- **Error detection** - Finding issues early

**Error types I check:**
- **Syntax errors** - Language syntax violations
- **Linting issues** - Code style violations
- **Import problems** - Missing or incorrect imports
- **Type errors** - Type mismatches
- **Configuration errors** - Invalid configuration

**Example workflow:**
```python
# Check entire project for errors
get_errors()

# Check specific files
get_errors(filePaths=[
    "/workspace/src/main.py",
    "/workspace/src/utils.py"
])

# Fix issues before commit
errors = get_errors()
if errors:
    # Fix issues found
    print("Found errors, fixing...")
```

### `create_new_workspace`

**What it does:** Initializes complete project structures

**When I use it:**
- Setting up new projects with proper structure
- Creating development environments
- Establishing project conventions
- Getting started with new frameworks

**Project types I create:**
- **Python projects** with proper structure and dependencies
- **MCP servers** for tool development
- **VS Code extensions** for editor enhancement
- **Next.js applications** for web development
- **Vite projects** for frontend development

**What gets created:**
- Project directory structure
- Configuration files (package.json, requirements.txt, etc.)
- Initial boilerplate code
- Development environment setup
- Build and run instructions

### `create_new_jupyter_notebook`

**What it does:** Creates Jupyter Notebook files for data science and analysis

**When I use it:**
- Data analysis and exploration
- Prototyping and experimentation
- Creating interactive documentation
- Research and educational content

**Notebook capabilities:**
- **Code cells** for Python, JavaScript, and other languages
- **Markdown cells** for documentation and explanations
- **Output display** for visualizations and results
- **Kernel management** for different environments

## Development Workflows

### Project Initialization Workflow
```python
# 1. Create project structure
create_new_workspace(query="Create a Python web application with Flask")

# 2. Get setup information
get_project_setup_info(projectType="python-project")

# 3. Create development tasks
create_and_run_task(task={
    "label": "Start Flask Server",
    "type": "shell", 
    "command": "python app.py",
    "group": "build",
    "isBackground": True
})

# 4. Install dependencies
run_in_terminal(
    command="pip install -r requirements.txt",
    explanation="Install project dependencies"
)
```

### Code Quality Assurance
```python
# 1. Check for errors
errors = get_errors()
if errors:
    print("Found issues that need fixing")

# 2. Run tests
run_in_terminal(
    command="python -m pytest",
    explanation="Run test suite"
)

# 3. Check linting
run_in_terminal(
    command="flake8 src/",
    explanation="Check code style"
)
```

### Build and Deployment
```python
# 1. Build project
run_in_terminal(
    command="npm run build",
    explanation="Build production version"
)

# 2. Run tests
run_in_terminal(
    command="npm test",
    explanation="Run test suite"
)

# 3. Deploy (if tests pass)
run_in_terminal(
    command="npm run deploy",
    explanation="Deploy to production"
)
```

## Development Best Practices

### Project Setup
1. **Use project templates** for consistent structure
2. **Set up proper configuration** from the beginning
3. **Configure build and run tasks** for easy development
4. **Establish coding standards** and linting rules
5. **Create documentation** as you develop

### Code Quality
1. **Check for errors regularly** during development
2. **Run tests frequently** to catch issues early
3. **Use linters and formatters** for consistent code
4. **Review code before committing** to main branch
5. **Document changes** for future reference

### Development Environment
1. **Use background processes** for servers
2. **Set up proper task management** for workflows
3. **Configure debugging** and error reporting
4. **Use version control** for all changes
5. **Keep dependencies updated** regularly

## Integration with Other Tools

### Combined Workflows
- **File Operations + Development Tools** → Create and manage code
- **MCP Tools + Development** → Build and test MCP servers
- **Browser Testing + Development** → Test web applications
- **AI Tools + Development** → Build AI-powered applications

### Development Patterns
1. **Write code** with file operations tools
2. **Test locally** with development tools
3. **Check quality** with error detection
4. **Build and deploy** with task management
5. **Monitor and debug** with tracing tools

## Environment Management

### Terminal Sessions
- **Persistent sessions** maintain state between commands
- **Background processes** for servers and long-running tasks
- **Command history** for easy repetition
- **Environment variables** for configuration

### Task Management
- **Organized tasks** for different development phases
- **Background monitoring** for active processes
- **Problem matching** for error detection
- **Task groups** for related operations

### Project Organization
- **Consistent structure** across different project types
- **Standard configuration** files and formats
- **Build and run scripts** for common operations
- **Development dependencies** properly managed

## Troubleshooting

### Common Development Issues

#### Command Not Found
- **Problem:** Shell command execution fails
- **Solution:** Check command path and installation
- **Prevention:** Use full paths for system commands

#### Permission Errors
- **Problem:** Cannot execute commands or access files
- **Solution:** Check file permissions and access rights
- **Prevention:** Ensure proper file system permissions

#### Build Failures
- **Problem:** Build process fails during compilation
- **Solution:** Check dependencies and configuration
- **Prevention:** Test build process regularly

#### Test Failures
- **Problem:** Test suite fails to pass
- **Solution:** Fix failing tests and code issues
- **Prevention:** Write tests that are robust and maintainable

---

**My Personal Notes:**

- I use development tools to maintain consistent development workflows
- Error checking prevents many issues before they reach production
- Background processes make development much more efficient
- Project setup tools save time and ensure consistency

**Last updated:** November 4, 2025
