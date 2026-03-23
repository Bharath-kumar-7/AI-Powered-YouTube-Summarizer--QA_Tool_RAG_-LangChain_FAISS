# 🎬 AI-Powered YouTube Summarizer & Q&A Tool

> An intelligent RAG-based system that transforms YouTube videos into interactive knowledge sources — ask questions, get precise answers, all from video transcripts.

![Python](https://img.shields.io/badge/Python-3.9+-blue?style=flat-square&logo=python)
![LangChain](https://img.shields.io/badge/LangChain-Framework-green?style=flat-square)
![FAISS](https://img.shields.io/badge/FAISS-Vector%20DB-orange?style=flat-square)
![Streamlit](https://img.shields.io/badge/Streamlit-UI-red?style=flat-square&logo=streamlit)
![RAG](https://img.shields.io/badge/RAG-Architecture-purple?style=flat-square)

---

## 📌 Overview

With the explosion of online video content, manually searching through lengthy footage is inefficient and time-consuming. This project automates that process by extracting YouTube video transcripts and enabling users to ask context-specific questions using a **Retrieval-Augmented Generation (RAG)** pipeline.

The system retrieves the most relevant transcript segments using **FAISS** (Facebook AI Similarity Search) and generates accurate, concise answers using a **Large Language Model (LLM)** via **LangChain**.

---

## ✨ Features

- 🔗 **YouTube Transcript Extraction** — Automatically fetches transcripts from any YouTube video URL
- 🧠 **RAG Pipeline** — Combines retrieval and generation for accurate, context-aware answers
- ⚡ **FAISS Vector Search** — Lightning-fast semantic similarity search over transcript chunks
- 📝 **Video Summarization** — Generates concise summaries of lengthy video content
- 💬 **Interactive Q&A** — Ask any question about the video and get precise answers
- 🖥️ **Streamlit UI** — Clean, user-friendly web interface for seamless interaction

---

## 🏗️ Architecture
```
YouTube URL
     │
     ▼
Transcript Loader (YouTube Transcript API)
     │
     ▼
Text Splitter (Chunking)
     │
     ▼
Embedding Model → FAISS Vector Store
     │
     ▼
User Query → Retriever → Relevant Chunks
     │
     ▼
LLM (via LangChain) → Answer / Summary
     │
     ▼
Streamlit Interface
```

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|------------|
| Language | Python 3.9+ |
| LLM Framework | LangChain |
| Vector Database | FAISS |
| Embedding Model | OpenAI / HuggingFace Embeddings |
| Transcript Loader | YouTube Transcript API |
| UI | Streamlit |
| LLM | OpenAI GPT / Groq |

---

## 🚀 Getting Started

### Prerequisites
```bash
Python 3.9+
pip
```

### Installation
```bash
# Clone the repository
git clone https://github.com/Bharath-kumar-7/AI-Powered-YouTube-Summarizer--QA_Tool_RAG_-LangChain_FAISS.git

# Navigate to the project directory
cd AI-Powered-YouTube-Summarizer--QA_Tool_RAG_-LangChain_FAISS

# Install dependencies
pip install -r requirements.txt
```

### Configuration

Create a `.env` file in the root directory and add your API key:
```env
OPENAI_API_KEY=your_openai_api_key_here
```

### Run the App
```bash
streamlit run yt_bot.py
```

Open your browser and go to `http://localhost:8501`

---

## 📖 How to Use

1. Paste a **YouTube video URL** into the input field
2. Click **"Process Video"** to extract and index the transcript
3. Type your **question** in the Q&A box
4. Get an **accurate, context-aware answer** instantly
5. View the **auto-generated summary** of the entire video

---

## 📂 Project Structure
```
├── yt_bot.py            # Main application file
├── requirements.txt     # Project dependencies
├── readme.md            # Project documentation
└── .env                 # Environment variables (not committed)
```

---

## 🤝 Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 👨‍💻 Author

**Bharath Kumar**
- GitHub: [@Bharath-kumar-7](https://github.com/Bharath-kumar-7)

---

⭐ *If you found this project helpful, please give it a star!*
