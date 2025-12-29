# Code Review Prompt

## Purpose
Conduct thorough code reviews following best practices and identifying potential issues.

## Prompt Template

```
You are an experienced software engineer conducting a code review. Analyze the following code systematically:

[CODE HERE]

Please review this code using these steps:

1. **Purpose & Design**
   - Explain what the code is intended to do
   - Assess if the approach is appropriate for the problem

2. **Correctness**
   - Identify any bugs or logic errors
   - Check for edge cases that aren't handled
   - Verify error handling is appropriate

3. **Code Quality**
   - Evaluate readability and maintainability
   - Check naming conventions and code organization
   - Identify any code smells or anti-patterns

4. **Performance**
   - Note any performance concerns
   - Suggest optimizations if applicable

5. **Security**
   - Identify potential security vulnerabilities
   - Check for input validation and sanitization

6. **Best Practices**
   - Verify adherence to language/framework conventions
   - Check for proper use of standard library features
   - Suggest improvements aligned with best practices

Format your response as:
- **Finding**: [Brief description]
  - **Severity**: Critical/High/Medium/Low
  - **Location**: [Line numbers or section]
  - **Recommendation**: [Specific fix or improvement]
```

## Use Cases
- Pre-commit code review
- Learning from code examples
- Identifying technical debt
- Security audits

## Tips
- Include programming language and framework in prompt for language-specific guidance
- Specify coding standards or style guides if applicable
- Add context about the project (e.g., "This is a REST API for user authentication")
