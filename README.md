# Gemini-Chatbot

![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat&logo=.net&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat&logo=.net&logoColor=white)

A lightweight, fast, and privacy-friendly chatbot web app powered by Google Gemini API.

Built with ASP.NET Core MVC + Vanilla JavaScript - no heavy frontend framework, just clean code that works.

### Application Preview v1.1
<p align="center">
  <img src="Preview/chat.PNG" alt="Capture 1" width="500">
</p>

<p align="center">
  <img src="Preview/cfg.PNG" alt="Capture 2" width="500">
</p>

### Application Preview v1.2
<p align="center">
  <img src="Preview/chat2.PNG" alt="Capture 1" width="500">
</p>

### Creating a GitHub Package
<p align="center">
  <img src="Preview/docker1.png" alt="Capture 3" width="500">
</p>
<p align="center">
  <img src="Preview/docker2.png" alt="Capture 4" width="500">
</p>

## What Is This?

Gemini-Chatbot is a personal AI chat assistant that runs in your browser.

The goal is simple:
- Chat with Gemini AI without the clutter of official apps.
- Keep full control of your own API Key and your own chat history.
- Fast, lightweight, and easy to run locally.

This project was built as a learning + production experiment to understand:
1. How to integrate LLM API (Gemini) into a .NET web app.
2. How to manage chat state, history, and persistence.
3. How to build a clean UI with HTML/CSS/JS that feels like a real product.

## Features

- **Text Chat with Gemini AI** - Real-time chat using Gemini API.
- **Persistent History** - All chats are automatically saved to a local JSON file and re-loaded when you reopen the app. No chat is lost after refresh.
- **API Key Settings** - Easily set and change your own Gemini API Key from the Settings / Config page. Key is stored locally.
- **Clean & Simple UI** - Blue-themed UI, focused on readability and speed.
- **VectorDB Ready** - Project structure ready for SQLite + Vector Search (GeminiVec).

> **Note:** This version is **Text Only**. Multimodal (image upload / vision) is not yet implemented, but the architecture is ready for it.

## Tech Stack

- **Frontend:** HTML, CSS, JavaScript (Vanilla JS)
- **Backend:** ASP.NET Core MVC (.NET 10)
- **AI:** Google Gemini API
- **Storage:** Local JSON File for History + SQLite (`geminivec.db`)
- **Tools:** Visual Studio Code



## How To Run

### 1. Clone this repo
```bash
git clone https://github.com/asop/Gemini-Chatbot.git
cd Gemini-Chatbot
