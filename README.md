# LexiClause AI: Legal Drafting Intelligence System

## 📌 Project Overview

LexiClause AI is a Generative AI-powered legal drafting assistant designed to help users retrieve, analyze, and generate legal clauses efficiently. The system uses semantic search and Large Language Models (LLMs) to provide context-aware legal clause suggestions.

This project aims to simplify legal drafting by enabling quick access to relevant clauses and generating accurate legal content based on user queries.

---

## 🚀 Features

* 🔍 Semantic Search for legal clauses
* 🤖 AI-powered clause generation using LLM
* 📄 Upload and process legal documents
* ⚡ Fast API backend integration
* 🌐 Interactive frontend interface
* 📊 Efficient data retrieval using Vector Database
* 🔄 Real-time query-response system

---

## 🛠️ Tech Stack

### Frontend

* HTML, CSS, JavaScript
* Tailwind CSS (for styling)

### Backend

* Python
* FastAPI

### AI & Data Processing

* LangChain
* Vector Database (for embeddings)
* Groq LLM API / OpenAI API (depending on setup)

---

## 🏗️ System Architecture

1. User inputs query from frontend
2. Request sent to FastAPI backend
3. Backend processes query using embeddings
4. Relevant clauses retrieved from vector database
5. LLM generates final response
6. Response sent back to frontend

---

## 📂 Project Structure

```
project/
│
├── frontend/          # UI components
├── backend/           # FastAPI server
├── data/              # Legal documents / clauses
├── embeddings/        # Vector database storage
├── main.py            # Entry point for backend
└── README.md
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone Repository

```
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

### 2️⃣ Backend Setup

```
cd backend
pip install -r requirements.txt
```

### 3️⃣ Run Backend Server

```
uvicorn main:app --reload
```

Server will run at:

```
http://localhost:8000
```

### 4️⃣ Frontend Setup

```
cd frontend
npm install
npm run dev
```

---

## 🔑 Environment Variables

Create a `.env` file in backend:

```
API_KEY=your_api_key_here
```

---

## 🧪 Usage

* Open frontend in browser
* Enter legal query
* System retrieves relevant clauses
* AI generates response

---

## 📈 Future Enhancements

* Multi-language support
* Advanced legal analytics
* Voice-based query system
* Integration with legal databases

---

## 📜 License

This project is for educational purposes.

---

## 💡 Conclusion

LexiClause AI improves legal drafting efficiency by combining semantic search with AI, reducing manual effort and enhancing accuracy in legal workflows.
