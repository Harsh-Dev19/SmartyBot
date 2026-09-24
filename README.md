---
title: MyFirstGenAiChatBot
emoji: 🔥
colorFrom: blue
colorTo: pink
sdk: gradio
sdk_version: 6.1.0
app_file: app.py
pinned: false
---

# 🔥 SmartyBot

<p align="center">
  <strong>A conversational GenAI chatbot powered by Google Gemini</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Gradio-FF7C00?style=for-the-badge&logo=gradio&logoColor=white">
  <img src="https://img.shields.io/badge/Gemini-4285F4?style=for-the-badge&logo=google&logoColor=white">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black">
</p>

---

## 💡 About

**SmartyBot** is a conversational AI chatbot built with **Python, Gradio, and Google's Gemini API**.

The project explores how a generative AI model can be integrated into a custom chatbot application while maintaining conversational context between messages.

Rather than being a simple API wrapper, SmartyBot combines an AI backend with a custom frontend experience to create a complete interactive chatbot.

---

## ✨ Features

- 🤖 Google Gemini-powered conversations
- 💬 Context-aware responses
- 🧠 Conversation memory during a session
- ⚡ Gradio-based AI application
- 🎨 Custom HTML & CSS interface
- 🖥️ JavaScript frontend interactions
- 🔐 Environment-based API key configuration
- 🌐 Hugging Face Spaces compatible
- 🐍 Python backend

---

## 🧠 How It Works

~~~text
                    USER
                      │
                      ▼
             ┌─────────────────┐
             │  Chat Interface │
             └────────┬────────┘
                      │
                      ▼
             ┌─────────────────┐
             │     Gradio      │
             └────────┬────────┘
                      │
                      ▼
             ┌─────────────────┐
             │     app.py      │
             │  Chat + Memory  │
             └────────┬────────┘
                      │
                      ▼
             ┌─────────────────┐
             │  Google Gemini  │
             │      API        │
             └────────┬────────┘
                      │
                      ▼
                AI Response
~~~

The application receives a user's message, maintains the current conversation context, sends the relevant information to Gemini, and returns the generated response to the interface.

---

## 🏗️ Architecture

~~~text
┌──────────────────────────────────────┐
│              FRONTEND                │
│          HTML • CSS • JS             │
└──────────────────┬───────────────────┘
                   │
                   ▼
┌──────────────────────────────────────┐
│               GRADIO                 │
│          Application Layer           │
└──────────────────┬───────────────────┘
                   │
                   ▼
┌──────────────────────────────────────┐
│               APP.PY                 │
│       Chat Logic + Context           │
└──────────────────┬───────────────────┘
                   │
                   ▼
┌──────────────────────────────────────┐
│          GOOGLE GEMINI API           │
│          Generative AI Model         │
└──────────────────────────────────────┘
~~~

---

## 📁 Project Structure

~~~text
SmartyBot/
│
├── app.py
├── index.html
├── script.js
├── style.css
├── requirements.txt
├── gitattributes
└── README.md
~~~

### Core Files

| File | Purpose |
|------|---------|
| `app.py` | Main Python application, Gemini integration and chatbot logic |
| `index.html` | Custom frontend structure |
| `style.css` | Frontend styling |
| `script.js` | Frontend interactions |
| `requirements.txt` | Python dependencies |
| `README.md` | Project documentation |

---

## 🛠️ Tech Stack

### AI & Backend

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-4285F4?style=for-the-badge&logo=google&logoColor=white)
![Gradio](https://img.shields.io/badge/Gradio-FF7C00?style=for-the-badge&logo=gradio&logoColor=white)

### Frontend

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

### Deployment

![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)

---

## ⚙️ Getting Started

### 1. Clone the repository

~~~bash
git clone https://github.com/Harsh-Dev19/SmartyBot.git
cd SmartyBot
~~~

### 2. Create a virtual environment

~~~bash
python -m venv venv
~~~

Activate it on Windows:

~~~bash
venv\Scripts\activate
~~~

### 3. Install dependencies

~~~bash
pip install -r requirements.txt
~~~

### 4. Configure the Gemini API key

Set your Gemini API key as an environment variable.

**Windows CMD:**

~~~cmd
set GEMINI_API_KEY=your_api_key_here
~~~

**PowerShell:**

~~~powershell
$env:GEMINI_API_KEY="your_api_key_here"
~~~

> Never hard-code your API key into the source code or commit it to GitHub.

### 5. Run SmartyBot

~~~bash
python app.py
~~~

The Gradio application will launch locally.

---

## 🔐 API Security

SmartyBot requires a Gemini API key to communicate with Google's AI service.

For local development, the key should be stored through an environment variable.

For Hugging Face Spaces, sensitive credentials should be stored using **Space Secrets** rather than being written directly into the repository.

~~~text
        Gemini API Key
              │
              ▼
     Environment / Secret
              │
              ▼
            app.py
              │
              ▼
        Gemini API
~~~

---

## 💬 Conversation Memory

SmartyBot maintains the ongoing conversation context so that follow-up messages can be interpreted more naturally.

For example:

~~~text
User
 │
 ├── "What is Python?"
 │
 ▼
SmartyBot
 │
 ├── Explains Python
 │
 ▼
User
 │
 └── "Who created it?"
        │
        ▼
   Context-aware reply
~~~

This allows follow-up questions to make use of information established earlier in the conversation.

---

## 🎯 Project Goals

SmartyBot was built to explore the practical side of generative AI application development.

### Key areas explored

- Integrating an LLM API into a Python application
- Working with Gemini
- Managing conversational context
- Building an interactive chatbot
- Connecting frontend and backend components
- Handling API credentials securely
- Deploying a GenAI application through Hugging Face

---

## 📌 Current Scope

### Included

- Gemini-powered text conversations
- Session-based conversation context
- Gradio application
- Custom frontend
- Hugging Face deployment support

### Not Included

- Voice conversations
- Image generation
- Local LLM inference
- User authentication
- Permanent database-backed chat history

---

## 🔮 Future Improvements

Possible directions for expanding SmartyBot:

- 🎙️ Voice input and output
- 📎 File and document conversations
- 🧠 More advanced memory
- 💾 Persistent conversation history
- 👤 Multiple user sessions
- 🔍 Web-assisted responses
- 🎨 More advanced UI interactions
- 🧩 Additional AI tools

---

## 📚 What I Learned

Building SmartyBot provided hands-on experience with:

- Generative AI APIs
- Gemini integration
- Gradio applications
- Conversational context management
- Python application development
- Frontend/backend integration
- API key security
- Hugging Face Spaces

---

## 🌐 Deployment

SmartyBot is designed as a **Gradio application** and can be deployed through Hugging Face Spaces.

The Space configuration is defined by the YAML metadata at the top of this README, while `app.py` serves as the application entry point.

---

## 👨‍💻 Project

**SmartyBot — MyFirstGenAiChatBot**

A hands-on exploration of conversational GenAI, Gemini API integration, chatbot architecture, and interactive application development.

---

<p align="center">

<b>Built with Python • Gemini • Gradio • HTML • CSS • JavaScript</b>

<br><br>

⭐ If you found SmartyBot interesting, consider starring the repository.

</p>
