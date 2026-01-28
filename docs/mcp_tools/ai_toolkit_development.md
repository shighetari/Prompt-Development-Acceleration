# AI Toolkit Development Tools

These are my go-to tools for building AI agents and applications. I rely on these for everything from initial project setup to performance monitoring. They're specifically designed for the Microsoft Agent Framework and work really well once you understand their strengths.

## Development Workflow Tools

### `aitk-get_agent_code_gen_best_practices`
**What it gives me:** Comprehensive guidance for building AI agents with the Microsoft Agent Framework

**When I use it:**
- Starting any new agent project
- Understanding best practices for agent architecture
- Learning about SDK selection and model choices
- Getting code samples and implementation patterns

**What I learn:**
- Model selection strategies (GitHub models vs Azure AI Foundry)
- SDK recommendations (Microsoft Agent Framework preferred)
- Code sample access for different scenarios
- Installation and setup procedures

**My typical approach:**
1. Start every agent project with this tool
2. Follow the model selection guidance carefully
3. Use the provided code samples as starting points
4. Pay attention to the `--pre` flag requirement for Agent Framework

### `aitk-get_ai_model_guidance`
**What it does:** Helps me choose the right AI model for my specific use case

**When I use it:**
- Selecting models for new projects
- Comparing different model providers
- Understanding cost and performance trade-offs
- Getting recommendations based on project requirements

**How I use it effectively:**
- Be specific about my use case when asking
- Consider both current needs and future scaling
- Evaluate based on the recommended hosts (GitHub, Azure AI Foundry)
- Think about integration requirements

### `aitk-get_agent_model_code_sample`
**What it provides:** Ready-to-use code samples for different agent scenarios

**When I find this most useful:**
- Quick start implementations
- Multi-turn conversation examples
- Tool integration patterns
- Different programming language options

**Categories I commonly use:**
- **Agent:** Single agent implementations
- **Chat:** Simple chat applications
- **MultiAgents:** Complex multi-agent systems
- **Workflow:** Orchestrated agent workflows

## Evaluation & Testing

### `aitk-evaluation_planner`
**What it does:** Guides me through setting up comprehensive evaluation frameworks

**When I use this:**
- Setting up evaluation for the first time
- When evaluation metrics are unclear
- Planning test datasets and evaluation strategies
- Understanding what evaluation information I need

**The process I follow:**
1. **Initial Assessment** - Check what information I already have
2. **Echo Existing Information** - See what's available vs what's needed
3. **Clarify Missing Information** - Fill in the gaps step by step
4. **Final Confirmation** - Make sure everything is complete

**What I need to provide:**
- Evaluation metrics (what I want to measure)
- Test queries (inputs for testing)
- Expected/actual responses (outputs to evaluate)
- Framework preferences (defaults to Azure AI Evaluation)

### `aitk-get_evaluation_code_gen_best_practices`
**What it provides:** Best practices for writing evaluation code

**When I use it:**
- After planning my evaluation approach
- Setting up automated evaluation pipelines
- Understanding evaluation framework options
- Writing evaluation metrics and tests

### `aitk-evaluation_agent_runner_best_practices`
**What it helps with:** Running agents against test datasets to collect responses

**When I find this valuable:**
- Collecting responses for evaluation
- Testing agent performance systematically
- Running batch tests against multiple queries
- Setting up automated testing workflows

## Monitoring & Performance

### `aitk-get_tracing_code_gen_best_practices`
**What it provides:** Guidance for implementing application tracing and monitoring

**When I use it:**
- Setting up performance monitoring
- Debugging agent behavior
- Understanding application flow
- Implementing OpenTelemetry tracing

**My implementation approach:**
1. Always start with `aitk-open_tracing_page` to set up the viewer
2. Follow the SDK-specific guidance for my chosen framework
3. Use localhost OTLP endpoints for development
4. Capture both traces and log events for complete visibility

**Supported SDKs I work with:**
- OpenAI SDK
- Microsoft Agent Framework
- Azure AI services
- Various other AI SDKs

### `aitk-open_tracing_page`
**What it does:** Opens the AI Toolkit trace viewer to monitor application performance

**When I use it:**
- Starting any traced application
- Debugging performance issues
- Monitoring agent behavior in real-time
- Analyzing application flow and bottlenecks

## Practical Usage Patterns

### New Agent Project Setup
1. **Get development guidance** → `aitk-get_agent_code_gen_best_practices`
2. **Choose model** → `aitk-get_ai_model_guidance`
3. **Get code samples** → `aitk-get_agent_model_code_sample`
4. **Set up tracing** → `aitk-open_tracing_page`
5. **Implement and test**

### Evaluation Setup
1. **Plan evaluation** → `aitk-evaluation_planner`
2. **Get evaluation best practices** → `aitk-get_evaluation_code_gen_best_practices`
3. **Set up agent runner** → `aitk-evaluation_agent_runner_best_practices`
4. **Implement evaluation code**

### Performance Monitoring
1. **Open trace viewer** → `aitk-open_tracing_page`
2. **Get tracing guidance** → `aitk-get_tracing_code_gen_best_practices`
3. **Implement monitoring**
4. **Analyze results**

## Limitations I Work Around

1. **Microsoft Agent Framework focus** - These tools are optimized for Microsoft's framework
2. **Interactive evaluation planning** - The evaluation planner requires back-and-forth interaction
3. **Code sample customization** - Samples need adaptation for specific use cases
4. **Authentication requirements** - Some features require proper Azure/GitHub setup

## Pro Tips I've Learned

1. **Always start with best practices** - Don't skip the foundational guidance
2. **Plan evaluation early** - Think about testing from the beginning
3. **Set up tracing before debugging** - It's much easier to debug with proper monitoring
4. **Use the right tool for the job** - Each tool has a specific purpose
5. **Follow the recommended workflows** - They're based on real-world experience

---

**My Personal Notes:**

- The `--pre` flag is critical for Agent Framework installation
- Tracing setup should happen before running applications
- Evaluation planning takes time but saves effort later
- Model selection impacts both performance and cost significantly

**Last updated:** November 4, 2025
