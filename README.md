# Chatbot 🤖

A simple AI-powered chatbot web app that can answer general questions and fetch real-time information from the internet when needed.

## Features

- 💬 Clean, minimal chat interface (dark theme, built with Tailwind CSS)
- 🧠 Powered by **Groq** (`openai/gpt-oss-120b`) for fast LLM responses
- 🌐 **Real-time web search** via Tavily API — the assistant automatically decides when it needs current information (weather, news, live data) vs. when it can answer from its own knowledge
- 🗂️ Per-session conversation memory using `threadId`, cached server-side with `node-cache`
- ⚡ Built with Express.js backend + vanilla JavaScript frontend

## Tech Stack

**Frontend:** HTML, Tailwind CSS, Vanilla JavaScript
**Backend:** Node.js, Express
**AI/LLM:** Groq SDK (`openai/gpt-oss-120b`)
**Web Search:** Tavily API
**Caching:** node-cache

## How It Works

1. User sends a message from the chat UI
2. Backend (`/chat` endpoint) forwards the conversation to Groq's LLM
3. If the question needs real-time/current information, the model calls a `webSearch` tool, which queries the Tavily API
4. The search results are fed back to the model, which generates a final natural-language response
5. Response is sent back to the frontend and displayed in the chat

## Getting Started

### Prerequisites
- Node.js installed
- A [Groq API key](https://console.groq.com/keys)
- A [Tavily API key](https://app.tavily.com)

### Installation

```bash
git clone https://github.com/sawni6/chatbot.git
cd chatbot
npm install
```

### Environment Variables

Create a `.env` file in the root directory:

```dotenv
GROQ_API_KEY=your_groq_api_key_here
TAVILY_API_KEY=your_tavily_api_key_here
```

> ⚠️ Never commit your `.env` file — it's already included in `.gitignore`.

### Run the app

```bash
npm start
```

The backend will start on `http://localhost:3001`.

Open `index.html` in your browser (or serve it with a tool like `npx serve .`) to use the chat interface.

## Project Structure

```
chatbot/
├── chatbot.js       # Core LLM logic (Groq + Tavily tool calling)
├── server.js        # Express server exposing the /chat API
├── index.html        # Chat UI
├── script.js         # Frontend logic (sending/receiving messages)
├── package.json
└── .env               # API keys (not committed)
```

## Future Improvements

- [ ] Add streaming responses for a more real-time chat feel
- [ ] Persist chat history in a database instead of in-memory cache
- [ ] Add user authentication for multiple chat sessions
- [ ] Deploy to a live hosting platform

---

Built as part of a personal learning journey into full-stack development and GenAI integration.
