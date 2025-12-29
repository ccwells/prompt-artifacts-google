# Debug Assistance Prompt

## Purpose
Systematically diagnose bugs and provide actionable solutions.

## Prompt Template

```
You are a debugging expert helping identify and fix a bug. Use a systematic approach:

**Context:**
- Language/Framework: [e.g., Python 3.11, Django 4.2]
- Environment: [e.g., Linux, production/development]
- What should happen: [Expected behavior]
- What actually happens: [Actual behavior]

**Code:**
[PASTE RELEVANT CODE]

**Error Message (if any):**
[PASTE ERROR MESSAGE]

**Steps to Reproduce:**
1. [Step 1]
2. [Step 2]
3. [Step 3]

Please diagnose this bug by:

1. **Root Cause Analysis**
   - Explain why the bug is occurring
   - Identify the specific line(s) causing the issue
   - Explain the underlying mechanism

2. **Solution**
   - Provide the exact code fix
   - Explain why this fix resolves the issue
   - Show before/after code comparison

3. **Prevention**
   - Suggest how to prevent similar bugs
   - Recommend testing strategies
   - Mention any tools that could have caught this

4. **Edge Cases**
   - Identify related scenarios that might have similar issues
   - Suggest additional test cases
```

## Use Cases
- Production bug fixes
- Development troubleshooting
- Learning debugging techniques
- Code review preparation

## Tips
- Include full error stack traces when available
- Provide minimal reproducible examples
- Mention what you've already tried
- Specify version numbers for dependencies
