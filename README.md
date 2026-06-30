# AI Career Twin

AI Career Twin is an AI-powered career advisor that analyzes a user's resume, skills, career goals, and career-related questions to provide personalized guidance using a Large Language Model (LLM).

---

##  Features

- 📄 Upload Resume (PDF)
- 🧠 Resume Text Extraction
- 💼 Analyze Skills
- 🎯 Career Goal Analysis
- ❓ Ask Career Questions
- 🤖 Personalized AI Career Advice
- ⚡ FastAPI Backend
- 🎨 React Frontend

---

##  Tech Stack

### Frontend
- React
- Axios
- CSS

### Backend
- FastAPI
- Ollama
- PyPDF
- Python

### AI Model
- Llama 3.2 (Ollama)

---

## 📂 Project Structure

```
AI-Career-Twin/
│
├── backend/
│   ├── main.py
│   ├── Career.json
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
└── README.md
```

---

##  Installation

### Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/AI-Career-Twin.git
```

### Backend

```bash
cd backend

python -m venv .venv

# Windows
.venv\Scripts\activate

pip install -r requirements.txt
```

Start Ollama

```bash
ollama serve
```

Download model

```bash
ollama pull llama3.2
```

Run backend

```bash
uvicorn main:app --reload
```

Backend runs on

```
http://127.0.0.1:8000
```

---

### Frontend

```bash
cd frontend

npm install

npm run dev
```

Frontend runs on

```
http://localhost:5173
```

---

## 📖 Usage

1. Upload your resume (.pdf)
2. Enter your skills
3. Enter your career goal
4. Ask a career-related question
5. Receive personalized AI guidance

Example Questions

- Should I become an AI Engineer or Data Engineer?
- What skills should I learn next?
- Should I pursue a Master's degree?
- Am I ready for an SRE role?
- How can I improve my resume?

---

##  Future Enhancements

- User Authentication
- Resume ATS Score
- Multi-Agent Career Analysis
- Career Roadmap Generator
- Job Description Matching
- Skill Gap Analysis
- Interview Preparation Agent
- Career Progress Tracking
- Chat History
- Cloud Deployment
---

## 📜 License

This project is licensed under the MIT License.
