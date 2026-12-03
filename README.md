# AI-Powered LinkedIn Post Generator

## Project Overview

The AI-Powered LinkedIn Post Generator is an AI agent application that automatically creates professional and engaging LinkedIn posts based on a user's topic and preferred language.

The application uses LangChain, LangGraph, and Google's Gemini model to classify topics and generate relevant LinkedIn content through a conditional multi-agent workflow.

## Technologies Used

- Python
- LangChain
- LangGraph
- Google Gemini API
- Pydantic
- Google Colab

## System Architecture

The application consists of three agents:

1. **Router Agent:** Analyzes the user's topic and classifies it into either Tech or General.
2. **Tech Writer Agent:** Generates professional LinkedIn posts for technology-related topics.
3. **General Writer Agent:** Generates engaging LinkedIn posts for non-technical topics.

## Workflow

1. The user provides a topic and preferred language.
2. The Router Agent analyzes the topic.
3. The topic is classified as Tech or General.
4. LangGraph uses conditional routing to select the appropriate Writer Agent.
5. The selected Writer Agent generates the LinkedIn post.
6. The final post is returned to the user.

## Conditional Routing Logic

- If the Router Agent classifies the topic as **Tech**, the workflow transfers control to the Tech Writer Agent.
- If the topic is classified as **General**, the workflow transfers control to the General Writer Agent.

Both Writer Agents return their generated posts to the final workflow output.

## Content Generation Requirements

The generated LinkedIn posts follow these guidelines:

- 2–4 short paragraphs.
- Professional and engaging tone.
- Clear and relevant content.
- The language selected by the user.
- A thoughtful question or call-to-action at the end.

## Demonstration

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

Both test cases successfully demonstrated the conditional handover and content generation process.

## Installation and Setup

Install the required libraries:

```bash
pip install langchain langchain-core langchain-google-genai langgraph pydantic
```

Configure your Google Gemini API key as a Colab Secret named `GEMINI_API_KEY`.

Run the notebook cells sequentially to initialize the Gemini model, create the agents, compile the LangGraph workflow, and generate LinkedIn posts.

## How to Use

Call the reusable generator function:

```python
result = generate_linkedin_post(
    topic="Artificial Intelligence in Healthcare",
    language="English"
)

print(result["category"])
print(result["final_post"])
```

## Conclusion

This project demonstrates how multiple specialized AI agents can collaborate through conditional routing to generate context-aware LinkedIn posts in different languages using LangChain and LangGraph.
