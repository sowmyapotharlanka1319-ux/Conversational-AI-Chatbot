# 🤖 Context-Aware AI Chatbot using FastAPI, Groq, and Streamlit

An intelligent conversational AI chatbot that provides **context-aware responses** using a Large Language Model (LLM).
The system uses **FastAPI as the backend API**, **Groq LLM for generating responses**, and **Streamlit for a ChatGPT-style user interface**.

The chatbot maintains **conversation memory per session**, enabling it to understand previous messages and generate coherent responses.

---

# 📌 Project Overview

This project demonstrates how to build a **modern AI chatbot system** with the following capabilities:

* Context-aware conversations
* Session-based chat history
* Streaming responses like ChatGPT
* Chat history sidebar
* Markdown rendering (code blocks, lists, tables)
* FastAPI backend for scalable API architecture
* Streamlit frontend for a modern chat interface

The system architecture separates the **LLM processing layer** from the **user interface**, making it modular and scalable.

---

# 🧠 Key Features

### 💬 Context-Aware Conversations

The chatbot remembers previous messages within a session and uses them as context when generating responses.

### ⚡ FastAPI Backend

Handles all API requests, processes prompts, and communicates with the LLM.

### 🤖 Groq LLM Integration

Uses Groq's high-performance LLM models for fast response generation.

### 🧠 Conversation Memory

Each user session maintains its own conversation history.

### 🎨 ChatGPT-style Streamlit UI

Interactive chat interface with:

* Chat bubbles
* Streaming responses
* Markdown formatting
* Chat history sidebar
* Clear chat button

### 📜 Markdown Rendering

The chatbot can render:

* Headings
* Bullet lists
* Tables
* Code blocks

### 📂 Multiple Chat Sessions

Users can create multiple conversations and switch between them.

---

# 🏗️ Project Architecture

```
User Interface (Streamlit)
        │
        ▼
 FastAPI Backend API
        │
        ▼
 Conversation Memory
        │
        ▼
 LangChain + Groq LLM
        │
        ▼
   AI Response
```

---

# 📁 Project Structure

```
context-aware-chatbot
│
├── app
│   ├── main.py          # FastAPI API server
│   ├── model.py         # LLM response generation
│   ├── memory.py        # Chat history storage
│   └── config.py        # API keys and configuration
│
├── streamlit_chat_app.py   # Streamlit chat interface
│
├── requirements.txt
└── README.md
```

---

# ⚙️ Installation


##  Install Dependencies

```
pip install -r requirements.txt
```

---

# 🔑 Environment Configuration

Create a `.env` file:

```
GROQ_API_KEY=your_groq_api_key
MODEL_NAME=openai/gpt-oss-120b
```

---

# 🚀 Running the Application

## Start FastAPI Backend

```
uvicorn app.main:app --reload
```

API will run at:

```
http://127.0.0.1:8000
```

Swagger Documentation:

```
http://127.0.0.1:8000/docs
```

---

## Start Streamlit Frontend

```
streamlit run streamlit_chat_app.py
```

Streamlit app opens at:

```
http://localhost:8501
```

---



# 🧩 API Endpoint

### Chat Endpoint

```
POST /chat
```

Request:

```
{
  "session_id": "12345",
  "message": "Explain neural networks"
}
```

Response:

```
{
  "response": "Neural networks are deep learning models inspired by the human brain..."
}
```

---

# 🛠 Technologies Used

| Technology | Purpose                        |
| ---------- | ------------------------------ |
| FastAPI    | Backend API framework          |
| Streamlit  | Chatbot UI                     |
| LangChain  | LLM orchestration              |
| Groq       | High-performance LLM inference |
| Python     | Core programming language      |

---

# 🔮 Future Improvements

The project can be extended with:

* Retrieval Augmented Generation (RAG)
* Vector database integration (FAISS / Chroma)
* Document chatbot (PDF, CSV, TXT)
* Agent-based tool usage
* Authentication and user accounts
* Chat analytics dashboard

---

# 📚 Learning Outcomes

This project demonstrates:

* Building production-ready AI APIs
* Integrating LLMs with web frameworks
* Managing conversation memory
* Creating modern AI chatbot interfaces
* Deploying AI applications

