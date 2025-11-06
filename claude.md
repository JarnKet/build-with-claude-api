# Building with Claude API

A hands-on learning project for understanding and implementing Anthropic's Claude API integration in Python.

## Overview

This project provides a comprehensive introduction to working with the Claude API through practical examples and interactive exercises. It covers everything from basic API setup to building sophisticated conversational AI applications.

## Project Structure

```
building-with-claude-api/
├── first-connect.py              # Basic API connection and setup
├── 001_requests.ipynb           # Introduction to Claude API requests
├── 001_requests_exercise.ipynb  # Interactive chatbot exercise
├── 002_system_prompt.ipynb      # Working with system prompts
├── 002_system_prompt_exercise.ipynb  # System prompt exercises
├── .env                         # Environment variables (API key)
├── .venv/                       # Python virtual environment
└── claude.md                    # This documentation file
```

## Dependencies

- **anthropic (0.71.0)**: Official Anthropic Python client
- **python-dotenv**: Environment variable management

Install dependencies:
```bash
pip install anthropic python-dotenv
```

## Configuration

1. Create a `.env` file with your Anthropic API key:
```
ANTHROPIC_API_KEY=your_api_key_here
```

2. The project uses the `claude-sonnet-4-5` model with a 1000 token limit for responses.

## Learning Modules

### Module 1: Basic API Requests (`001_requests.ipynb`)

**Objective**: Learn fundamental Claude API interactions

**Key Concepts**:
- API client initialization and configuration
- Making structured API requests
- Handling JSON responses
- Managing conversation history

**Core Functions**:
- `add_user_message(messages, message)`: Add user input to conversation
- `add_assistant_message(messages, response)`: Log assistant responses
- `chat(user_message, system_prompt=None)`: Main API interaction function

### Module 2: System Prompts (`002_system_prompt.ipynb`)

**Objective**: Master system prompt implementation for persona control

**Key Features**:
- System prompt design and implementation
- Conditional prompt passing
- Example: Math tutor persona with step-by-step guidance
- Role-based AI interactions

**Example System Prompt**:
```python
MATH_TUTOR_PROMPT = """You are a helpful math tutor that guides students step-by-step..."""
```

### Module 3: Interactive Chatbot (`001_requests_exercise.ipynb`)

**Objective**: Build a real-time conversational interface

**Features**:
- Continuous conversation loop
- User input handling
- Real-time response generation
- Complete conversation state management

## Quick Start

1. **Basic API Connection**:
```python
from anthropic import Anthropic
import os
from dotenv import load_dotenv

load_dotenv()
client = Anthropic(api_key=os.getenv("ANTHROPIC_API_KEY"))
```

2. **Simple Chat Function**:
```python
def chat(user_message, system_prompt=None):
    messages = [{"role": "user", "content": user_message}]

    if system_prompt:
        response = client.messages.create(
            model="claude-sonnet-4-5",
            max_tokens=1000,
            system=system_prompt,
            messages=messages
        )
    else:
        response = client.messages.create(
            model="claude-sonnet-4-5",
            max_tokens=1000,
            messages=messages
        )

    return response.content[0].text
```

3. **Interactive Chatbot**:
```python
while True:
    user_input = input("You: ")
    if user_input.lower() in ['quit', 'exit']:
        break

    response = chat(user_input)
    print(f"Claude: {response}")
```

## Architecture Patterns

### Conversation Management
- **Message List**: Maintains ordered conversation history
- **Role-based Structure**: Clear separation of user/assistant messages
- **State Persistence**: Messages persist across API calls

### Helper Functions
- **Modular Design**: Separate functions for common operations
- **Parameter Flexibility**: Optional system prompts for persona control
- **Clean Interfaces**: Simple, intuitive function signatures

## Best Practices Implemented

1. **Security**: Environment variables for API keys
2. **Error Handling**: Proper response validation
3. **Code Organization**: Modular helper functions
4. **Documentation**: Clear comments and examples
5. **Virtual Environment**: Isolated dependency management

## Learning Outcomes

After completing this project, you will understand:

- **API Integration**: How to properly set up and use Claude API
- **Conversation Management**: Techniques for maintaining dialogue state
- **System Prompts**: Creating and implementing AI personas
- **Interactive Applications**: Building real-time chat interfaces
- **Security Practices**: Proper API key management
- **Code Architecture**: Clean, maintainable API integration patterns

## Next Steps

Consider extending the project with:
- Conversation persistence (saving/loading chats)
- Multi-turn dialogue with context awareness
- Streaming responses for real-time interaction
- Error handling and retry mechanisms
- Integration with web frameworks (Flask, FastAPI)
- Advanced system prompt engineering

## Resources

- [Anthropic Claude API Documentation](https://docs.anthropic.com/claude/reference)
- [Anthropic Python Client GitHub](https://github.com/anthropics/anthropic-sdk-python)
- [Claude API Best Practices](https://docs.anthropic.com/claude/docs)

---

*This project is designed as an educational resource for learning Claude API integration. It provides hands-on experience with practical examples and real-world applications.*