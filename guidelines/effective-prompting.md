# Effective Prompting Guidelines

This document outlines best practices for writing effective prompts based on Google's recommended approach to prompt engineering.

## Core Principles

### 1. Be Clear and Specific

**What**: Provide explicit, unambiguous instructions about what you want the model to do.

**Why**: Clear instructions reduce misinterpretation and improve output quality.

**Best Practices**:
- State your goal explicitly
- Define any specialized terms or context
- Specify constraints or requirements upfront
- Avoid vague language like "help me with" or "something about"

**Example**:
```
❌ Bad: "Write something about Python"
✅ Good: "Write a 200-word explanation of Python list comprehensions for intermediate developers, including syntax and two practical examples"
```

### 2. Provide Context

**What**: Include relevant background information that helps the model understand the task.

**Why**: Context helps the model tailor responses appropriately and maintain consistency.

**Best Practices**:
- Describe the audience or use case
- Specify the domain or industry
- Include relevant background information
- State assumptions explicitly

**Example**:
```
"You are helping a startup CTO evaluate database options. The application will handle 
100K daily active users with primarily read-heavy workloads and needs sub-100ms query latency."
```

### 3. Use Examples (Few-Shot Learning)

**What**: Provide examples of the desired input-output format.

**Why**: Examples clarify expectations more effectively than descriptions alone.

**Best Practices**:
- Include 2-3 examples for complex tasks
- Show diverse examples that cover edge cases
- Use consistent formatting across examples
- Label examples clearly (Input/Output or Example 1, 2, 3)

**Example**:
```
Convert these product descriptions to concise bullet points:

Example 1:
Input: "This high-quality stainless steel water bottle keeps drinks cold for 24 hours 
and hot for 12 hours. It features a leak-proof lid and comes in five colors."
Output:
- Material: Stainless steel
- Cold retention: 24 hours
- Hot retention: 12 hours
- Features: Leak-proof lid
- Available colors: 5

Now convert: [your input here]
```

### 4. Break Down Complex Tasks

**What**: Decompose large tasks into smaller, sequential steps.

**Why**: Simpler subtasks are easier to execute correctly and allow for better error handling.

**Best Practices**:
- Use numbered steps or sequential instructions
- Have each step build on previous results
- Consider chain-of-thought prompting for reasoning tasks
- Allow intermediate outputs to be verified

**Example**:
```
Analyze this code for bugs:

1. First, explain what the code is intended to do
2. Then, identify any syntax errors
3. Next, find logical errors or edge cases that aren't handled
4. Finally, suggest specific fixes for each issue found
```

### 5. Specify Output Format

**What**: Define the structure, style, and format of the desired response.

**Why**: Structured output is easier to parse, validate, and use in downstream applications.

**Best Practices**:
- Request specific formats (JSON, markdown, bullet points, etc.)
- Define required fields or sections
- Specify length constraints when relevant
- Include formatting examples

**Example**:
```
Generate a product review analysis in JSON format with these exact fields:
{
  "sentiment": "positive|negative|neutral",
  "rating": 1-5,
  "key_themes": ["theme1", "theme2"],
  "summary": "one sentence summary"
}
```

### 6. Assign a Role or Persona

**What**: Tell the model to adopt a specific perspective or expertise level.

**Why**: Roles help calibrate tone, depth, and style of responses.

**Best Practices**:
- Choose roles that match your task domain
- Be specific about expertise level
- Include relevant personality traits if needed
- Combine role with audience specification

**Example**:
```
You are a senior software architect with 15 years of experience in distributed systems. 
Explain CAP theorem to a junior developer who just completed a bootcamp.
```

### 7. Use Constraints and Boundaries

**What**: Set explicit limits on what the model should or shouldn't do.

**Why**: Constraints prevent irrelevant content and focus responses on what matters.

**Best Practices**:
- Specify word/character limits
- List topics to avoid
- Define acceptable/unacceptable approaches
- Set quality or style requirements

**Example**:
```
Summarize this article in exactly 3 bullet points, maximum 20 words each. 
Focus only on factual information, omitting opinions and editorial commentary.
```

### 8. Iterate and Refine

**What**: Test prompts and improve them based on actual outputs.

**Why**: Prompting is empirical—what works must be validated through testing.

**Best Practices**:
- Start simple and add complexity as needed
- Test with diverse inputs
- Document what changes improve results
- Version your prompts

### 9. Handle Edge Cases

**What**: Anticipate and specify behavior for unusual inputs or scenarios.

**Why**: Edge case handling improves robustness and reliability.

**Best Practices**:
- Consider empty inputs, extremes, and ambiguous cases
- Specify fallback behavior
- Include edge case examples
- Test boundary conditions

### 10. Request Step-by-Step Reasoning

**What**: Ask the model to show its work or explain its reasoning process.

**Why**: Makes outputs more transparent, debuggable, and often more accurate.

**Best Practices**:
- Use phrases like "think step by step" or "explain your reasoning"
- Request intermediate calculations or logic
- Ask for justification of conclusions
- Useful for math, logic, and analytical tasks

**Example**:
```
Solve this problem step by step, showing all your work:

A store offers a 20% discount on items over $50, plus an additional 10% off for members.
If an item costs $80 and the customer is a member, what is the final price?

Please:
1. Show the calculation for the first discount
2. Show the calculation for the second discount
3. Provide the final price
```

## Common Patterns

### Chain of Thought
For complex reasoning tasks, prompt the model to think through the problem step by step before providing an answer.

### Few-Shot Prompting
Provide multiple examples to establish a pattern, then ask the model to apply that pattern to new input.

### Structured Output
Request responses in specific formats (JSON, YAML, tables) for easier parsing and integration.

### Role-Based Prompting
Assign expertise or perspective to shape the response style and depth.

## Anti-Patterns to Avoid

- ❌ Being too vague or open-ended
- ❌ Assuming the model knows your context
- ❌ Mixing multiple unrelated tasks in one prompt
- ❌ Not specifying output format for structured data
- ❌ Using overly complex or convoluted instructions
- ❌ Not testing with diverse inputs

## Testing Your Prompts

1. **Baseline Test**: Run your prompt with typical inputs
2. **Edge Cases**: Test with unusual, empty, or extreme inputs
3. **Consistency**: Run the same prompt multiple times to check variability
4. **Variation**: Try paraphrasing inputs to ensure robustness
5. **Evaluation**: Define success criteria and measure against them

## Resources

- [Google AI Prompt Best Practices](https://ai.google.dev/docs/prompt_best_practices)
- [Gemini API Prompting Guide](https://ai.google.dev/gemini-api/docs/prompting-intro)
