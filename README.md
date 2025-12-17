# 🔐 QueryGuard AI

SchemaTalk AI is a **secure, observable SQL agent** that lets users interact with relational databases using natural language.

It uses **Groq-powered LLaMA-3 models**, **LangChain SQL Agents**, and **Streamlit** to provide a real-time, chat-based interface with strong safety and transparency guarantees.


## ✨ Key Features

- 🔐 **Secure Database Login**
  - Supports SQLite, PostgreSQL, and MySQL
  - Credentials stored only in session state

- 🧠 **Groq LLaMA-3 SQL Agent**
  - Natural language → SQL conversion
  - Schema-aware query generation

- 🛡️ **Read-Only Query Enforcement**
  - Prevents INSERT, UPDATE, DELETE, DROP
  - Uses prompt-level guardrails

- 🔍 **Full SQL Transparency**
  - Displays executed SQL queries
  - Tracks agent tool usage

- ⚡ **Real-Time Token Streaming**
  - ChatGPT-like streaming responses
  - Powered by LangChain callbacks

- 💾 **Session State Persistence**
  - Login, chat history, and agent state preserved

