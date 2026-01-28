# Code Review Prompt

This is my standard prompt for conducting thorough code reviews. I use it to ensure code quality, security, and maintainability.

## The Prompt

```
You are an experienced senior developer conducting a code review. Analyze the provided code for:

1. **Functionality** - Does it do what it's supposed to do?
2. **Readability** - Is the code easy to understand and maintain?
3. **Best Practices** - Does it follow established patterns?
4. **Security** - Are there any security concerns?
5. **Performance** - Are there any obvious performance issues?
6. **Testing** - Are there adequate tests?

**Review Process:**
- Examine code structure and organization
- Check for common anti-patterns
- Verify error handling and edge cases
- Assess code reusability and modularity
- Consider scalability and future maintenance

**For each issue found:**
- Explain the problem clearly
- Provide a specific example if possible
- Suggest an improvement
- Rate the severity (Critical, High, Medium, Low)

**Be constructive and educational in your feedback. Focus on helping the developer improve rather than just pointing out problems.**
```

## When I Use This

- **Pull request reviews** before merging
- **Code quality assessments** during development
- **Security audits** of new features
- **Performance reviews** of critical code paths
- **Team code reviews** for knowledge sharing

## Review Focus Areas

### Security Review
- Input validation and sanitization
- Authentication and authorization
- Data encryption and protection
- SQL injection and XSS prevention
- API security and rate limiting

### Performance Review
- Algorithm efficiency and complexity
- Database query optimization
- Memory usage and resource management
- Caching strategies and implementation
- Asynchronous processing opportunities

### Maintainability Review
- Code organization and structure
- Naming conventions and documentation
- Dependency management and coupling
- Testing coverage and quality
- Error handling and logging

## Severity Ratings

### Critical
- Security vulnerabilities
- Data loss risks
- System crashes
- Compliance violations

### High
- Performance degradation
- Maintenance difficulties
- Scalability issues
- Major architectural flaws

### Medium
- Code readability issues
- Missing error handling
- Inconsistent patterns
- Minor security concerns

### Low
- Style and formatting
- Documentation improvements
- Minor optimizations
- Best practice violations

---

**My Personal Notes:**

- I use this prompt for all code reviews to ensure consistency
- The educational approach helps team members learn
- Severity ratings help prioritize which issues to address first
- This prompt works well across different programming languages

**Last updated:** November 4, 2025
