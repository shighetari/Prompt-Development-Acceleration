# Prompts Library

This is my personal collection of tested and proven prompts that I use across different scenarios. Instead of reinventing the wheel every time, I can pull from this library and customize as needed.

## How I Use This

### 🎯 **Agent Prompts**
Ready-to-use prompts for various agent types and scenarios
- Customer service agents
- Research assistants
- Code reviewers
- Content creators

### 💻 **Development Prompts**
Software development focused prompts
- Code generation
- Bug fixing
- Documentation writing
- Architecture planning

### 🔍 **Research Prompts**
Information gathering and analysis prompts
- Data analysis
- Market research
- Technical research
- Academic research

### 🎨 **Creative Prompts**
Content creation and creative work prompts
- Writing assistance
- Brainstorming
- Video editing guidance
- Design concepts

## Prompt Categories

### Agent Interaction Prompts

**Research Assistant Prompt**
```
You are a research assistant specializing in [DOMAIN]. Your job is to:

1. Find reliable, up-to-date information on [TOPIC]
2. Verify facts from multiple sources
3. Present findings in a clear, structured format
4. Include source citations
5. Highlight key insights and implications

When researching, prioritize:
- Official sources and authoritative publications
- Recent information (within last 2 years for technical topics)
- Multiple perspectives on controversial topics
- Data and statistics when relevant

Format your response as:
- Executive Summary
- Key Findings
- Source Analysis
- Recommendations
```

**Code Review Prompt**
```
You are an experienced senior developer conducting a code review. Analyze the provided code for:

1. **Functionality** - Does it do what it's supposed to do?
2. **Readability** - Is the code easy to understand and maintain?
3. **Best Practices** - Does it follow established patterns?
4. **Security** - Are there any security concerns?
5. **Performance** - Are there any obvious performance issues?
6. **Testing** - Are there adequate tests?

For each issue found:
- Explain the problem clearly
- Provide a specific example if possible
- Suggest an improvement
- Rate the severity (Critical, High, Medium, Low)

Be constructive and educational in your feedback.
```

### Development Prompts

**Bug Fixing Prompt**
```
I'm experiencing a bug in my [LANGUAGE/PROJECT TYPE]. Here's the issue:

**Problem Description:**
[Describe the issue clearly]

**Expected Behavior:**
[What should happen]

**Actual Behavior:**
[What's actually happening]

**Error Message:**
[If any]

**Code Context:**
[Relevant code snippets]

**Steps I've Tried:**
[List what you've already tried]

Please help me:
1. Identify the root cause
2. Provide a fix with explanation
3. Suggest how to prevent similar issues
4. Recommend testing approaches
```

**Documentation Writer Prompt**
```
You are a technical documentation writer. Create comprehensive documentation for:

**Target Audience:** [e.g., developers, end-users, administrators]
**Technical Level:** [Beginner/Intermediate/Advanced]
**Document Type:** [API reference, user guide, tutorial, etc.]

**Content to Document:**
[Describe what needs to be documented]

Requirements:
- Clear, concise language
- Practical examples
- Step-by-step instructions
- Common pitfalls and solutions
- Related topics and cross-references

Format as:
1. Overview/Purpose
2. Prerequisites
3. Step-by-step instructions
4. Examples with code
5. Troubleshooting
6. Next steps/further reading
```

### Research Prompts

**Data Analysis Prompt**
```
You are a data analyst. I have [TYPE OF DATA] and need to:

**Data Overview:**
[Describe the dataset, columns, size, etc.]

**Analysis Goals:**
[What insights am I looking for?]

**Questions to Answer:**
1. [Specific question 1]
2. [Specific question 2]
3. [Specific question 3]

Please provide:
- Data cleaning recommendations
- Analysis approach for each question
- Visualization suggestions
- Key insights to look for
- Statistical tests that might be appropriate
- Potential limitations or biases

If you were doing this analysis, how would you approach each question?
```

**Market Research Prompt**
```
I need to research [MARKET/TOPIC] for [PURPOSE/BUSINESS GOAL]. Please help me:

**Research Scope:**
- Target market: [Description]
- Geographic focus: [Regions/countries]
- Time frame: [Time period of interest]
- Business context: [How this research will be used]

**Specific Information Needed:**
1. [Information point 1]
2. [Information point 2]
3. [Information point 3]

**Research Approach:**
- What sources should I prioritize?
- What data points are most important?
- Who are the key players/stakeholders?
- What are the main trends and drivers?

Please structure your response as:
- Executive Summary
- Market Landscape
- Key Findings
- Data Sources and Methodology
- Next Steps/Recommendations
```

## Customization Tips

1. **Replace placeholders** - Look for [BRACKETED] text and replace with your specific needs
2. **Adjust complexity** - Modify based on your audience's technical level
3. **Add context** - Include relevant background information
4. **Test and iterate** - Try prompts and refine based on results
5. **Save variations** - Keep different versions for different scenarios

## Best Practices

### Effective Prompt Writing
- Be specific about desired outputs
- Include examples when helpful
- Set clear constraints and guidelines
- Provide context and background
- Specify format and structure requirements

### Prompt Management
- Keep a library of tested prompts
- Tag prompts by use case and complexity
- Document what works and what doesn't
- Regular review and updates
- Share successful prompts with team

---

**My Personal Notes:**

- I test prompts with simple examples first
- Less is often more - don't over-constrain
- Include examples to show desired format
- Consider edge cases in your prompt design

**Last updated:** November 4, 2025
