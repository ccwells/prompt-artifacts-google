# Example: API Documentation Generation

This example demonstrates how to apply Google's prompting principles to generate high-quality API documentation.

## The Task
Generate documentation for a REST API endpoint.

## Poor Prompt (What NOT to do)

```
Write API docs for the user endpoint
```

**Problems:**
- Too vague and open-ended
- No context about the API
- No output format specified
- Missing critical details about the endpoint

## Good Prompt (Following Best Practices)

```
You are a technical writer creating REST API documentation for developers.

Generate comprehensive documentation for the following API endpoint:

**Endpoint Details:**
- Method: POST
- Path: /api/v1/users
- Purpose: Create a new user account
- Authentication: Required (Bearer token)

**Request Body Schema:**
{
  "email": "string (required, valid email format)",
  "username": "string (required, 3-20 characters, alphanumeric)",
  "password": "string (required, min 8 characters)",
  "full_name": "string (optional)"
}

**Response Codes:**
- 201: User created successfully
- 400: Invalid input data
- 401: Unauthorized (missing or invalid token)
- 409: User already exists (duplicate email/username)

**Success Response Schema (201):**
{
  "user_id": "string (UUID)",
  "email": "string",
  "username": "string",
  "created_at": "string (ISO 8601 timestamp)"
}

Please structure the documentation with these sections:

1. **Overview**: Brief description of what the endpoint does
2. **Authentication**: Required auth method and how to include it
3. **Request**: HTTP method, URL, headers, and body schema with field descriptions
4. **Response**: Possible status codes and response body schemas
5. **Example**: Complete curl command and sample response
6. **Error Handling**: Common error scenarios and how to resolve them

Use markdown formatting with code blocks for JSON examples. Make it clear and developer-friendly.
```

## Why This Prompt Works

### ✅ Clear Role Assignment
- Specifies "technical writer creating REST API documentation for developers"
- Sets appropriate tone and expertise level

### ✅ Specific Context
- Provides all technical details upfront
- Includes schemas, response codes, authentication requirements
- No ambiguity about what needs to be documented

### ✅ Defined Output Structure
- Lists exact sections needed
- Specifies markdown format with code blocks
- Requests specific elements (curl command, examples)

### ✅ Target Audience
- "Developer-friendly" sets the appropriate technical level
- Implies practical, actionable content

### ✅ Complete Information
- All necessary technical details provided
- No need for the model to make assumptions
- Includes edge cases (error codes, validation rules)

## Expected Output Quality

The good prompt will generate documentation that:
- Has consistent structure and formatting
- Includes practical, copy-paste-ready examples
- Covers error cases and how to handle them
- Uses appropriate technical terminology
- Is immediately usable by developers

## Key Takeaways

1. **Front-load context**: Provide all details before asking for output
2. **Structure the task**: Break complex documentation into clear sections
3. **Specify format**: Request exact output structure (markdown, code blocks)
4. **Include examples**: Schema definitions make expectations crystal clear
5. **Define audience**: "Developer-friendly" shapes tone and depth appropriately

## Variations

To adapt this prompt for different scenarios:

- **Internal API**: Add context about team conventions and existing documentation style
- **Public API**: Emphasize clarity and include more detailed explanations
- **Specific framework**: Mention the framework (e.g., "FastAPI", "Express.js") for framework-specific conventions
- **Different output format**: Change to OpenAPI/Swagger spec, Postman collection, etc.
