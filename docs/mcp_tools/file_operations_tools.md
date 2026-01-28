# File Operations Tools

I use these tools for reading, writing, and manipulating local files in my workspace. They're fundamental for development, documentation, and project management.

## Core File Operations

### `read_file`

**What it does:** Reads the contents of a file from the workspace

**When I use it:**
- Reading configuration files
- Analyzing code files
- Reviewing documentation
- Examining data files

**Parameters I work with:**
- `filePath`: Absolute path to the file
- `offset`: Line number to start reading (optional, defaults to 1)
- `limit`: Maximum number of lines to read (optional)

**Example usage:**
```python
# Read entire file
read_file(filePath="/path/to/file.txt")

# Read specific lines
read_file(filePath="/path/to/file.py", offset=50, limit=20)

# Read file sections
read_file(filePath="/config/app.json", offset=1, limit=50)
```

### `create_file`

**What it does:** Creates new files with specified content

**When I use it:**
- Writing configuration files
- Creating documentation
- Generating code files
- Storing processed data

**Parameters I provide:**
- `filePath`: Absolute path where file should be created
- `content`: Content to write to the file

**Example workflow:**
```python
# Create a new configuration file
create_file(
    filePath="/workspace/config/database.json",
    content="""{
    "host": "localhost",
    "port": 5432,
    "database": "myapp",
    "username": "user"
}"""
)

# Create documentation
create_file(
    filePath="/workspace/docs/agent-setup.md",
    content="# Agent Setup Guide\n\nThis guide explains how to set up your agent."
)
```

### `replace_string_in_file`

**What it does:** Replaces specific text content in existing files

**When I use it:**
- Updating configuration values
- Modifying code sections
- Fixing documentation errors
- Refactoring content

**Parameters I need:**
- `filePath`: Absolute path to the file
- `oldString`: Exact text to replace (must be unique)
- `newString`: Replacement text

**My approach:**
1. **Read first** to understand context
2. **Include enough context** (3-5 lines) to make replacement unique
3. **Verify oldString matches exactly** including whitespace
4. **Test changes** to ensure they work

**Example:**
```python
# Update configuration value
replace_string_in_file(
    filePath="/config/app.json",
    oldString="    \"port\": 5432",
    newString="    \"port\": 3306"
)
```

### `insert_edit_into_file`

**What it does:** Inserts new code/content into existing files

**When I use it:**
- Adding new functions to code
- Inserting documentation sections
- Adding configuration entries
- Extending existing files

**When to use instead of replace:**
- When replace_string_in_file fails
- When adding content in the middle of files
- When working with complex file structures

**Best practices:**
```python
# Use comments to represent unchanged regions
insert_edit_into_file(
    filePath="/src/utils.py",
    explanation="Add new utility function",
    code="""# ...existing code...

def new_utility_function():
    \"\"\"A helpful utility function.\"\"\"
    return "useful result"

# ...existing code..."""
)
```

## Directory Operations

### `create_directory`

**What it does:** Creates new directory structures

**When I use it:**
- Setting up project structures
- Creating organized file hierarchies
- Building documentation layouts
- Organizing assets and resources

**Features:**
- **Recursive creation** - Creates all parent directories as needed
- **No need for mkdir checks** - Handles existing directories gracefully
- **Absolute paths only** - Must use full file paths

**Example usage:**
```python
# Create project structure
create_directory(dirPath="/workspace/project/src/components")
create_directory(dirPath="/workspace/project/tests/integration")
create_directory(dirPath="/workspace/project/docs/api")

# Create documentation structure
create_directory(dirPath="/workspace/docs/guides/development")
create_directory(dirPath="/workspace/docs/guides/deployment")
```

### `list_dir`

**What it does:** Lists directory contents

**When I use it:**
- Understanding project structure
- Finding files for specific purposes
- Auditing directory organization
- Discovering available resources

**Example workflow:**
```python
# List workspace contents
list_dir(path="/workspace")

# List specific directories
list_dir(path="/workspace/src")
list_dir(path="/workspace/docs")

# Check directory structure
list_dir(path="/workspace/project")
```

## File Search and Analysis

### `file_search`

**What it does:** Searches for files using glob patterns

**When I use it:**
- Finding files by extension
- Locating configuration files
- Discovering code files
- Finding documentation resources

**Pattern examples I use:**
```python
# Find all Python files
file_search(query="**/*.py")

# Find configuration files
file_search(query="**/*.json")
file_search(query="**/*.yaml")
file_search(query="**/*.yml")

# Find documentation
file_search(query="**/*.md")

# Find in specific directories
file_search(query="src/**/*.js")
file_search(query="docs/**/*.txt")

# Find by name patterns
file_search(query="**/test_*")
file_search(query="**/*config*")
```

### `grep_search`

**What it does:** Searches for text patterns within files

**When I use it:**
- Finding specific code patterns
- Searching for function definitions
- Locating configuration values
- Finding documentation references

**Parameters I use:**
- `query`: Text pattern or regex to search for
- `includePattern`: Optional file type filtering
- `isRegexp`: Whether query is a regex pattern
- `maxResults`: Limit number of results

**Search examples:**
```python
# Find function definitions
grep_search(query="def my_function", includePattern="**/*.py")

# Find import statements
grep_search(query="import", includePattern="**/*.py")

# Find configuration values
grep_search(query="database_url", includePattern="**/*.json")

# Regex search
grep_search(query=r"error|Error|ERROR", isRegexp=True)

# Search in specific files
grep_search(query="TODO", includePattern="**/*.md")
```

### `semantic_search`

**What it does:** Performs intelligent code and documentation search

**When I use it:**
- Finding relevant code sections
- Discovering documentation topics
- Understanding code relationships
- Researching implementation patterns

**Advantages over grep_search:**
- **Contextual understanding** of code and content
- **Semantic matching** rather than just text matching
- **Natural language queries** work well
- **Better for research** and exploration

### `list_code_usages`

**What it does:** Finds all references, definitions, and implementations of symbols

**When I use it:**
- Understanding code relationships
- Finding all usages of functions/classes
- Refactoring and code cleanup
- Understanding codebase architecture

**Parameters I provide:**
- `symbolName`: Name of function, class, variable, etc.
- `filePaths`: Optional list of files to search in

## Code Analysis Tools

### `get_errors`

**What it does:** Detects compile and lint errors in files

**When I use it:**
- **Before committing code** - Check for issues
- **After editing files** - Verify changes are correct
- **During development** - Find and fix problems early
- **Code quality assurance** - Maintain high standards

**What I check:**
- Syntax errors
- Lint violations
- Style issues
- Import problems
- Type errors

### `get_project_setup_info`

**What it does:** Provides project setup guidance based on project type

**When I use it:**
- Setting up new projects
- Understanding project structures
- Getting build and run instructions
- Learning about dependencies

**Supported project types:**
- Python script/project
- MCP server
- Model Context Protocol server
- VS Code extension
- Next.js application
- Vite project

## Common File Operations Workflows

### Project Setup
```python
# 1. Create project structure
create_directory("/workspace/my-project")
create_directory("/workspace/my-project/src")
create_directory("/workspace/my-project/tests")
create_directory("/workspace/my-project/docs")

# 2. Create initial files
create_file("/workspace/my-project/README.md", content="# My Project")
create_file("/workspace/my-project/src/main.py", content="# Main code here")

# 3. Set up configuration
create_file("/workspace/my-project/requirements.txt", content="requests\nflask")
```

### Code Refactoring
```python
# 1. Read existing file
content = read_file("/workspace/src/utils.py")

# 2. Analyze with semantic search
semantic_search(query="utility functions")

# 3. Find usages
list_code_usages(symbolName="helper_function")

# 4. Make changes
replace_string_in_file(
    filePath="/workspace/src/utils.py",
    oldString="def old_function():",
    newString="def new_function():"
)
```

### Documentation Updates
```python
# 1. Read current documentation
read_file("/workspace/docs/api-reference.md")

# 2. Search for specific topics
grep_search(query="authentication", includePattern="**/*.md")

# 3. Update sections
replace_string_in_file(
    filePath="/workspace/docs/api-reference.md",
    oldString="## Authentication\n\nBasic auth information here.",
    newString="## Authentication\n\nJWT-based authentication is now supported."
)
```

## Best Practices I Follow

### File Management
1. **Use absolute paths** consistently
2. **Read before writing** to understand context
3. **Backup important files** before major changes
4. **Organize files logically** in directory structures
5. **Version control integration** for tracking changes

### Code Analysis
1. **Check for errors** before making changes
2. **Use semantic search** for understanding code
3. **Find all usages** before refactoring
4. **Understand dependencies** before making changes
5. **Test changes** after modifications

### Search Strategies
1. **Start broad, then narrow** search patterns
2. **Use multiple search methods** for comprehensive results
3. **Combine file search and grep** for precise results
4. **Leverage semantic search** for research
5. **Document search patterns** that work well

## Error Handling

### Common Issues

#### File Not Found
- **Problem:** File path doesn't exist
- **Solution:** Use `list_dir` to find correct paths
- **Prevention:** Verify file existence before operations

#### Permission Denied
- **Problem:** Cannot read/write file
- **Solution:** Check file permissions and access
- **Prevention:** Ensure proper file system access

#### Malformed Replacements
- **Problem:** `oldString` doesn't match exactly
- **Solution:** Read file first, include more context
- **Prevention:** Use precise matching with sufficient context

#### Large File Issues
- **Problem:** Files too large to read entirely
- **Solution:** Use offset and limit parameters
- **Prevention:** Process large files in sections

---

**My Personal Notes:**

- Always read files before modifying them
- Semantic search is incredibly powerful for understanding code
- Error checking prevents many issues before they happen
- File organization makes everything easier to find and manage

**Last updated:** November 4, 2025
