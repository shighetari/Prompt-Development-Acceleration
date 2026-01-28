# Microsoft Documentation Tools

I use these tools to access official Microsoft and Azure documentation quickly and efficiently. Instead of navigating through Microsoft Learn websites, I can search and fetch specific documentation directly.

## Available Tools

### `microsoft_docs_search`

**What it does:** Searches official Microsoft and Azure documentation and returns up to 10 high-quality content chunks

**When I use it:**
- Researching Azure services and capabilities
- Finding official Microsoft documentation
- Looking for best practices and guidance
- Getting quick overviews of Microsoft technologies

**Search parameters I work with:**
- `query`: The search topic or question
- `question`: Legacy parameter (use `query` instead)

**My effective search strategies:**

1. **Service-specific searches:**
   ```
   "Azure AI Foundry agent development"
   "Azure OpenAI API best practices"
   "Microsoft Agent Framework getting started"
   ```

2. **Code sample searches:**
   ```
   "Python Azure AI examples"
   "C# agent framework samples"
   "JavaScript Microsoft Graph API"
   ```

3. **Tutorial and guide searches:**
   ```
   "Azure AI Foundry tutorial"
   "Microsoft Bot Framework guide"
   "Azure Functions documentation"
   ```

**Example usage:**
```python
# Search for Azure AI Foundry documentation
microsoft_docs_search(
    query="Azure AI Foundry agent development best practices"
)

# Search for code samples
microsoft_docs_search(
    query="Python Azure OpenAI code examples"
)

# Search for specific service guidance
microsoft_docs_search(
    query="Azure AI Foundry pricing and quotas"
)
```

**What I get back:**
- Up to 10 relevant content chunks
- Each chunk is self-contained and optimized for fast retrieval
- Includes article titles, URLs, and content excerpts
- Content from official Microsoft Learn and sources

### `microsoft_code_sample_search`

**What it does:** Searches for code snippets and examples in official Microsoft Learn documentation

**When I use it:**
- Finding practical implementation examples
- Getting started with Microsoft technologies
- Learning best practices through code
- Building prototypes and applications

**Parameters I use:**
- `query`: Descriptive query for code samples
- `language`: Optional filter by programming language

**Supported languages I commonly use:**
- `csharp` - C# .NET examples
- `javascript` - Node.js and browser examples
- `python` - Python examples
- `typescript` - TypeScript examples
- `java` - Java examples
- `powershell` - PowerShell scripts
- `azurecli` - Azure CLI commands

**My search approach:**

1. **General technology examples:**
   ```
   microsoft_code_sample_search(
       query="Azure AI Foundry agent setup",
       language="python"
   )
   ```

2. **Specific feature examples:**
   ```
   microsoft_code_sample_search(
       query="Azure OpenAI chat completions",
       language="csharp"
   )
   ```

3. **Integration examples:**
   ```
   microsoft_code_sample_search(
       query="Microsoft Graph API authentication",
       language="javascript"
   )
   ```

**Example results I get:**
- Complete, runnable code samples
- Implementation patterns and best practices
- Configuration examples
- Integration with other services

### `microsoft_docs_fetch`

**What it does:** Fetches and converts complete Microsoft documentation pages to markdown

**When I use it:**
- Getting complete step-by-step procedures
- Accessing detailed troubleshooting guides
- Retrieving full API documentation
- Building comprehensive reference materials

**Parameters I provide:**
- `url`: Must be a valid Microsoft.com domain link

**When I use this vs search:**
- **Use search when:** I need quick answers or want to explore topics
- **Use fetch when:** I need complete, detailed information from a specific page

**My workflow for comprehensive research:**
1. **Start with search** to find relevant documentation
2. **Identify key pages** that contain the information I need
3. **Fetch complete pages** for detailed reference
4. **Extract specific sections** I need for my project

**Example usage:**
```python
# Fetch complete Azure AI Foundry getting started guide
microsoft_docs_fetch(
    url="https://learn.microsoft.com/en-us/azure/ai-foundry/quickstarts/get-started-code"
)

# Fetch detailed API reference
microsoft_docs_fetch(
    url="https://learn.microsoft.com/en-us/azure/ai-foundry/openai/how-to/chat-completions"
)

# Fetch troubleshooting guide
microsoft_docs_fetch(
    url="https://learn.microsoft.com/en-us/azure/ai-foundry/troubleshooting/common-issues"
)
```

## Usage Patterns

### Development Workflow Integration

**When building Microsoft-based solutions:**
1. **Architecture planning** → Search for conceptual documentation
2. **Implementation** → Find code samples and examples
3. **Configuration** → Get specific setup instructions
4. **Troubleshooting** → Fetch detailed troubleshooting guides

**Example workflow for Azure AI project:**
```python
# Step 1: Understand the service
docs = microsoft_docs_search(
    query="Azure AI Foundry overview and concepts"
)

# Step 2: Get implementation guidance
samples = microsoft_code_sample_search(
    query="Azure AI Foundry project setup",
    language="python"
)

# Step 3: Fetch detailed setup instructions
setup_guide = microsoft_docs_fetch(
    url="https://learn.microsoft.com/en-us/azure/ai-foundry/quickstarts/get-started-code"
)
```

### Research and Learning

**For learning new Microsoft technologies:**
1. **Overview search** to understand what the technology does
2. **Code sample search** to see practical applications
3. **Documentation fetch** for comprehensive understanding
4. **Best practices search** for implementation guidance

### Problem Solving

**When encountering issues:**
1. **Search for common problems** in the technology area
2. **Find troubleshooting guides** using specific error terms
3. **Fetch complete troubleshooting documentation** for detailed solutions

## Content Types I Access

### Conceptual Documentation
- Service overviews and architecture
- Conceptual guides and explanations
- Best practices and design patterns
- Security and compliance information

### How-To Guides
- Step-by-step tutorials
- Configuration instructions
- Implementation walkthroughs
- Migration and upgrade guides

### API Reference
- Complete API documentation
- Parameter and response specifications
- Code examples and usage patterns
- Integration guides

### Troubleshooting
- Common issues and solutions
- Error code references
- Diagnostic procedures
- Performance optimization

## Best Practices I Follow

### Effective Search Strategies
1. **Use specific terminology** from Microsoft documentation
2. **Include service names** in search queries
3. **Specify your use case** to get relevant results
4. **Use multiple searches** to explore different aspects

### Content Quality Assessment
1. **Check publication dates** to ensure current information
2. **Verify sources** are from official Microsoft domains
3. **Cross-reference multiple sources** for important decisions
4. **Look for examples** to understand practical usage

### Documentation Usage
1. **Fetch complete pages** when implementing features
2. **Save key documentation** for offline reference
3. **Bookmark frequently used pages** for quick access
4. **Update references** when Microsoft updates content

## Integration with Other Tools

### Combined Workflows
- **GitHub + Microsoft Docs** → Example code from docs + GitHub file operations
- **AI Development + Microsoft Docs** → Agent development guidance + implementation examples
- **Browser Testing + Microsoft Docs** → Documentation verification + practical testing

### Code Development
1. **Search for implementation patterns**
2. **Get code samples for reference**
3. **Fetch complete documentation for detailed guidance**
4. **Implement using best practices from documentation**
5. **Test and verify against official examples**

---

**My Personal Notes:**

- Microsoft documentation is incredibly comprehensive but can be overwhelming
- The combination of search and fetch tools gives me both breadth and depth
- Code samples are often the quickest way to understand implementation
- I save frequently used documentation for quick reference

**Last updated:** November 4, 2025
