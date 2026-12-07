# AI-Powered Code Generation with LiteLLM and GPT-4o

## Overview

This project demonstrates how to integrate OpenAI's GPT-4o model through the LiteLLM framework to generate software engineering solutions programmatically.

The application sends a structured prompt to an LLM and receives code generation responses, showcasing the basics of AI-driven development workflows and agent-based software systems.

This exercise was developed as part of the **AI Agent Developer Specialization** from **Vanderbilt University**.

---

## Features

- Integration with OpenAI GPT-4o
- LiteLLM abstraction layer
- Environment-based API key configuration
- Structured chat-based prompting
- Automated code generation examples
- Foundation for AI agents and developer assistants

---

## Technologies Used

- Python 3.14
- LiteLLM
- OpenAI GPT-4o
- Google Colab (initial implementation)
- VS Code

---

## Project Structure

```text
.
├── firstlesson.py
├── README.md
└── requirements.txt
```

---

## Installation

### Clone the repository

```bash
git clone https://github.com/yourusername/ai-code-generation-demo.git
cd ai-code-generation-demo
```

### Create a virtual environment

```bash
python -m venv venv
```

Activate the environment:

#### Windows

```bash
venv\Scripts\activate
```

#### Linux / macOS

```bash
source venv/bin/activate
```

### Install dependencies

```bash
pip install litellm openai
```

---

## Configuration

Set your OpenAI API Key as an environment variable.

### Windows PowerShell

```powershell
$env:OPENAI_API_KEY="YOUR_API_KEY"
```

### Linux / macOS

```bash
export OPENAI_API_KEY="YOUR_API_KEY"
```

### Python

```python
import os

os.environ["OPENAI_API_KEY"] = "YOUR_API_KEY"
```

> Never commit your API keys to GitHub.

---

## Example Code

```python
from litellm import completion

response = completion(
    model="openai/gpt-4o",
    messages=[
        {
            "role": "user",
            "content": "Write a function to swap keys and values in a dictionary."
        }
    ]
)

print(response.choices[0].message.content)
```

---

## Example Prompt

```text
Write a function to swap the keys and values in a dictionary.
```

### Example Response

```python
def swap_dictionary(data):
    return {value: key for key, value in data.items()}
```

---

## What I Learned

Through this project I gained hands-on experience with:

- Calling Large Language Models from Python
- Using LiteLLM as a unified abstraction layer
- Managing API credentials securely
- Designing chat-based prompts
- Understanding the architecture of AI-powered applications
- Building the foundations for autonomous AI agents

---

## Challenges Encountered

One of the first issues encountered was an API billing limitation:

```text
RateLimitError: You have no credits remaining.
```

This highlighted the importance of:

- API usage monitoring
- Billing configuration
- Rate limit management
- Error handling in AI applications

---

## Future Improvements

- Add streaming responses
- Implement tool calling
- Create a multi-agent architecture
- Integrate Retrieval-Augmented Generation (RAG)
- Add memory and conversation persistence
- Build a web interface with Streamlit

---

## Educational Context

This project was completed as part of:

**AI Agent Developer Specialization**  
**Vanderbilt University**

Focus areas:

- Generative AI
- AI Agents
- LLM Application Development
- Prompt Engineering
- Agentic Workflows


LinkedIn: https://linkedin.com/in/yourprofile
