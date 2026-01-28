# 🚀 Quick Reference Cheatsheet

*Your essential guide to the MCP documentation system*

---

## 📁 Quick File Locator

| Task | File Location | Purpose |
|------|---------------|---------|
| **Start Here** | `README.md` | Main navigation hub |
| **New Project** | `templates/project_setup_template.md` | Project initialization |
| **Agent Config** | `templates/agent_config_template.md` | Agent configuration |
| **Research Workflow** | `workflows/research_to_report_workflow.md` | Research process |
| **Code Workflow** | `workflows/code_development_workflow.md` | Development process |
| **GitHub Guide** | `development/github_integration_guide.md` | GitHub integration |

---

## 🛠️ MCP Tools Quick Commands

### GitHub Operations
```bash
# Search repositories
mcp_github_github_search_repositories(query="user:facebook language:python", sort="stars")

# Get file contents
mcp_github_github_get_contents(owner="username", repo="repo", path="src")

# List issues
mcp_github_github_list_issues(owner="username", repo="repo", state="open")

# Create PR
mcp_github_github_create_pull_request(owner="username", repo="repo", ...)
```

### AI Toolkit
```python
# Agent setup
aitk-get_agent_code_gen_best_practices(host="GitHub")

# Evaluation
aitk-evaluation_planner()
aitk-get_evaluation_code_gen_best_practices()

# Tracing
aitk-get_tracing_code_gen_best_practices(language="python", sdk="agent-framework")
```

### Browser Automation
```javascript
// Navigate
mcp_microsoft_pla_browser_navigate(url="https://example.com")

// Interact
mcp_microsoft_pla_browser_click(element="button", ref="element_ref")

// Take screenshot
mcp_microsoft_pla_browser_take_screenshot(filename="screenshot.png")
```

---

## 🎯 Common Prompt Templates

### Research Assistant
```
You are a research assistant. Research [TOPIC] and provide:
1. Executive summary
2. Key findings (3-5 points)
3. Supporting data/sources
4. Implications and recommendations
Focus on recent, reliable sources from 2024-2025.
```

### Code Review
```
Review this [CODE/LANGUAGE] code for:
- Security issues
- Performance problems
- Best practice violations
- Maintainability concerns
Provide specific recommendations with examples.
```

### Bug Fixing
```
Debug this [CODE/LANGUAGE] issue:
[CODE SNIPPET/ERROR MESSAGE]

Provide:
1. Root cause analysis
2. Step-by-step fix
3. Testing verification
4. Prevention measures
```

---

## ⚡ Lightning Workflows

### 🔍 Research → Report (30 min)
1. `aitk-evaluation_planner()` - Define scope
2. Use research prompts from `prompts/research_prompts/`
3. `mcp_github_github_search_repositories()` - Find examples
4. `mcp_microsoftdocs_microsoft_docs_search()` - Get official docs
5. Follow `workflows/research_to_report_workflow.md`

### 💻 Code → Deploy (2 hours)
1. Use `templates/project_setup_template.md`
2. Follow `workflows/code_development_workflow.md`
3. Use code prompts from `prompts/development_prompts/`
4. Test with browser automation
5. Deploy via GitHub integration guide

### 🧠 Agent Setup (15 min)
1. Copy `templates/agent_config_template.md`
2. Use `agent_configs/research_agent_example.md` for reference
3. Call `aitk-get_agent_code_gen_best_practices()`
4. Customize for your use case

---

## 🎨 File Operations Quick Reference

### Create Project Structure
```run_in_terminal
create_directory(dirPath="/path/to/project")
create_file(filePath="/path/to/file.md", content="...")
```

### Search & Find
```bash
# Find files
file_search(query="**/*.{py,js,md}")

# Search content
grep_search(query="function_name|class_name", isRegexp=true)
semantic_search(query="API integration workflow")
```

### Git Operations
```bash
# Check changes
get_changed_files()

# Terminal commands
run_in_terminal(command="git status", explanation="Check git status")
```

---

## 🔧 Browser Automation Patterns

### Basic Page Interaction
```javascript
// Wait for page load
mcp_microsoft_pla_browser_wait_for(text="Welcome", time=10)

// Fill form
mcp_microsoft_pla_browser_fill_form(fields=[
  {name: "email", type: "textbox", ref: "email_field", value: "user@example.com"},
  {name: "submit", type: "checkbox", ref: "terms_checkbox", value: true}
])

// Submit
mcp_microsoft_pla_browser_click(element="submit button", ref="submit_btn")
```

### Data Extraction
```javascript
// Get page content
mcp_microsoft_pla_browser_evaluate(
  function: () => document.querySelector('.results').innerText
)

// Take screenshot
mcp_microsoft_pla_browser_take_screenshot(fullPage=true, filename="data.png")
```

---

## 🎯 Decision Tree

| Need | Action | File |
|------|--------|------|
| **Start new project** | Copy setup template | `templates/project_setup_template.md` |
| **Build agent** | Use agent template + best practices | `templates/agent_config_template.md` + `aitk-get_agent_code_gen_best_practices()` |
| **Research topic** | Follow research workflow | `workflows/research_to_report_workflow.md` |
| **Code review** | Use development prompts | `prompts/development_prompts/code_review_prompt.md` |
| **GitHub integration** | Follow integration guide | `development/github_integration_guide.md` |
| **Browser automation** | Use automation patterns | `mcp_tools/browser_automation_tools.md` |

---

## 🏃‍♂️ Emergency Commands

```bash
# Find any file
grep_search(query="TODO|FIXME|HACK", isRegexp=false)

# Get all prompts
read_file(filePath="/home/francisco/Work/testing_playground/docs/prompts")

# Quick project setup
create_new_workspace(query="simple web application with React")

# List all tools
aitk-get_agent_code_gen_best_practices()
```

---

## 💡 Pro Tips

1. **Always start with `README.md`** - Complete navigation hub
2. **Use templates as starting points** - Customize, don't recreate
3. **Follow workflows for consistency** - Proven patterns work best
4. **Check `prompts/` first** - Someone probably wrote a similar prompt
5. **Browser automation is your friend** - Test before deploying
6. **GitHub integration saves time** - Automate repetitive tasks

---

## 🔗 Cross-Reference Map

```
📖 README.md (Start Here)
├── 🛠️ MCP Tools → `mcp_tools/`
├── 🤖 Agents → `agent_configs/` + `templates/`
├── 💬 Prompts → `prompts/`
├── 📋 Workflows → `workflows/`
├── 📝 Templates → `templates/`
└── 💻 Development → `development/`
```

---

*Last Updated: November 4, 2025*
*For full details, see `README.md`*