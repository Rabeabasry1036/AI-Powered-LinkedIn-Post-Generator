# AI-Powered LinkedIn Post Generator

## Project Overview

I developed this project to generate professional and engaging LinkedIn posts automatically based on a user's chosen topic and preferred language.

In this project, I used LangChain, LangGraph, and Google's Gemini model to build a multi-agent AI workflow. The system classifies topics and automatically selects the appropriate writing agent using conditional routing.

## Technologies Used

- Python
- LangChain
- LangGraph
- Google Gemini API
- Pydantic
- Google Colab

## System Architecture

I designed the application with three specialized AI agents:

1. **Router Agent:** Analyzes the user's topic and classifies it into either Tech or General.
2. **Tech Writer Agent:** Generates professional LinkedIn posts for technology-related topics.
3. **General Writer Agent:** Generates engaging LinkedIn posts for non-technical topics.

## Workflow

The application follows these steps:

1. The user provides a topic and preferred language.
2. The Router Agent analyzes the given topic.
3. The topic is classified into either Tech or General.
4. LangGraph applies conditional routing to select the appropriate Writer Agent.
5. The selected Writer Agent generates the LinkedIn post.
6. The final generated post is returned as the output.

## Conditional Routing Logic

I implemented conditional routing using LangGraph to manage the handover between agents.

- If the Router Agent classifies a topic as **Tech**, the workflow transfers control to the Tech Writer Agent.
- If the topic is classified as **General**, the workflow transfers control to the General Writer Agent.

Both Writer Agents generate the final LinkedIn post and return it to the workflow.

## Content Generation Requirements

I designed the Writer Agents to follow these guidelines:

- Generate 2–4 short paragraphs.
- Maintain a professional and engaging tone.
- Provide clear and relevant content.
- Follow the language selected by the user.
- End with a thoughtful question or call-to-action.

## Demonstration

I tested the application using the following two test cases:

### Test Case 1: Technology Topic

- **Topic:** Artificial Intelligence in Healthcare
- **Language:** English
- **Classification:** Tech
- **Selected Agent:** Tech Writer Agent

### Test Case 2: General Topic

- **Topic:** Remote Work and Productivity
- **Language:** Bengali
- **Classification:** General
- **Selected Agent:** General Writer Agent

Both test cases successfully demonstrated topic classification, conditional handover, and LinkedIn post generation in the requested languages.

## Installation and Setup

First, install the required Python libraries:

```bash
pip install langchain langchain-core langchain-google-genai langgraph pydantic
```

Add your Google Gemini API key to Google Colab Secrets and save it with the name `GEMINI_API_KEY`.

Run the notebook cells sequentially to initialize the Gemini model, create the AI agents, compile the LangGraph workflow, and generate LinkedIn posts.

## How to Use

I created a reusable function named `generate_linkedin_post()` to generate posts by providing a topic and preferred language.

Example:

```python
result = generate_linkedin_post(
    topic="Artificial Intelligence in Healthcare",
    language="English"
)

print(result["category"])
print(result["final_post"])
```

## Conclusion

Through this project, I explored how multiple specialized AI agents can work together using LangChain and LangGraph. I implemented conditional routing to classify topics and select the appropriate Writer Agent, enabling the generation of professional LinkedIn posts in multiple languages.
