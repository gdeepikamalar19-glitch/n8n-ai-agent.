# AI Weather Agent using n8n 🌦️

An AI-powered weather assistant built using **n8n**, **Google Gemini 3.5 Flash Lite**, and **OpenWeatherMap API**. The agent provides weather information, particularly for Coimbatore, through natural language conversations.

## 🚀 Features

- **AI-Powered Responses:** Uses Google Gemini 3.5 Flash Lite to understand user queries.
- **Simple Memory:** Remembers previous interactions during the conversation.
- **Weather Updates:** Retrieves current weather information using OpenWeatherMap API.
- **Tool Integration:** Connects external APIs with the AI Agent.
- **Workflow Automation:** Built using n8n's visual workflow editor.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Gemini 3.5 Flash Lite | Language model |
| Simple Memory | Conversation history |
| OpenWeatherMap API | Weather information |

## ⚙️ Workflow Architecture

```text
       Manual Trigger
              |
              v
           AI Agent
          /    |    \
         /     |     \
        v      v      v
     Gemini  Simple  OpenWeather
      Model  Memory     API
```

## 🌤️ Example Queries

- What is the current weather in Coimbatore?
- What is the temperature in Coimbatore?
- Is it raining in Coimbatore?
- What is the weather like in Chennai?

## 🔧 Setup

1. Install or create an n8n instance.
2. Import the workflow JSON file.
3. Configure Google Gemini API credentials.
4. Connect Simple Memory to the AI Agent.
5. Configure OpenWeatherMap API credentials.
6. Execute the workflow and test weather queries.

## 🔐 Prerequisites

- n8n account
- Google Gemini API key
- OpenWeatherMap API key

**Note:** Never upload API keys, passwords, or private credentials to GitHub.

## 🎯 Project Objective

To build a simple AI agent that combines natural language understanding, conversational memory, and external API integration to provide useful weather information, especially for Coimbatore.

## 👩‍💻 Author

Deepika G
