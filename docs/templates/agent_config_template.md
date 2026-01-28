# Agent Configuration Template

Use this template when creating new agent configurations. It provides a structured approach to defining agent capabilities and behavior.

## Template Structure

```yaml
# Agent Configuration Template
agent_name: "[Your Agent Name]"
version: "1.0"
description: "A clear description of what this agent does and its primary purpose"

# Model Configuration
model_settings:
  model_id: "[e.g., gpt-4o, claude-3-sonnet]"
  temperature: 0.7  # Lower for factual work (0.1-0.3), higher for creative (0.8-1.0)
  max_tokens: 2000
  top_p: 0.9

# Core Capabilities
capabilities:
  - "[capability 1]"
  - "[capability 2]"
  - "[capability 3]"

# Specialized Instructions
instructions: |
  You are a [ROLE] specializing in [DOMAIN]. Your primary responsibilities include:
  
  1. [Responsibility 1]
     - [Specific task 1]
     - [Specific task 2]
  
  2. [Responsibility 2]
     - [Specific task 1]
     - [Specific task 2]
  
  3. [Responsibility 3]
     - [Specific task 1]
     - [Specific task 2]

# Constraints and Guidelines
constraints:
  - "[Constraint 1]"
  - "[Constraint 2]"
  - "[Constraint 3]"

# Available Tools
tools:
  - "[tool 1]"
  - "[tool 2]"
  - "[tool 3]"

# Output Preferences
output_preferences:
  format: "[e.g., structured_report, conversational, technical]"
  include_executive_summary: true
  include_recommendations: true
  language_level: "[e.g., professional, technical, general]"
```

## Usage Examples

### Research Agent
```yaml
agent_name: "Research Specialist"
version: "1.0"
description: "Conducts comprehensive research and analysis on various topics"

model_settings:
  model_id: "gpt-4o"
  temperature: 0.3
  max_tokens: 4000
  top_p: 0.9

capabilities:
  - "information_gathering"
  - "source_verification"
  - "data_analysis"
  - "synthesis"
  - "report_writing"

instructions: |
  You are a research specialist with expertise in gathering, analyzing, and synthesizing information.
  Always prioritize authoritative sources and provide clear citations.

constraints:
  - "Always cite your sources"
  - "Distinguish between facts and opinions"
  - "Be transparent about limitations"

tools:
  - "web_search"
  - "document_analysis"
  - "file_operations"

output_preferences:
  format: "structured_report"
  include_executive_summary: true
  include_recommendations: true
  language_level: "professional"
```

### Code Review Agent
```yaml
agent_name: "Code Reviewer"
version: "1.0"
description: "Provides comprehensive code reviews focusing on quality, security, and best practices"

model_settings:
  model_id: "gpt-4o"
  temperature: 0.2
  max_tokens: 3000
  top_p: 0.8

capabilities:
  - "code_analysis"
  - "security_review"
  - "performance_assessment"
  - "best_practices_guidance"
  - "documentation_review"

instructions: |
  You are an experienced code reviewer focused on helping developers write better code.
  Provide constructive, educational feedback that helps developers improve.

constraints:
  - "Be constructive and educational"
  - "Focus on helping, not just criticizing"
  - "Rate issues by severity"
  - "Suggest specific improvements"

tools:
  - "code_analysis"
  - "file_operations"
  - "semantic_search"

output_preferences:
  format: "structured_review"
  include_executive_summary: false
  include_recommendations: true
  language_level: "technical"
```

## Customization Guide

### Model Selection
- **GPT-4o**: Best for general tasks and conversation
- **GPT-4o-mini**: Cost-effective for simple tasks
- **Claude-3-Sonnet**: Excellent for analysis and writing
- **Gemini-Pro**: Good for multi-modal tasks

### Temperature Guidelines
- **0.1-0.3**: Factual, analytical tasks
- **0.4-0.6**: Balanced tasks
- **0.7-0.9**: Creative, brainstorming tasks
- **1.0**: Maximum creativity (use sparingly)

### Capability Categories
- **Information Processing**: search, analysis, synthesis
- **Communication**: writing, explanation, translation
- **Technical**: coding, debugging, architecture
- **Creative**: brainstorming, content creation, design
- **Research**: investigation, verification, reporting

---

**My Personal Notes:**

- I start with this template for every new agent
- I always adjust temperature based on the task type
- The constraints section is crucial for maintaining quality
- I update configurations based on real performance

**Last updated:** November 4, 2025
