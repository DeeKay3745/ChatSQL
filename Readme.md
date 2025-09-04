# 📚 Student Database & AI-Powered API

This project is a **FastAPI + Streamlit** application powered by
**LangChain**.\
It connects to a **SQLite database (`student.db`)** and exposes
endpoints to interact with student data while also providing AI-enhanced
features via **LangChain, OpenAI, and Groq integrations**.

---

## 🚀 Features

- ✅ **SQLite Database Integration** -- manage student records with
  ease.\
- ✅ **FastAPI Backend** -- provides RESTful APIs for database
  queries.\
- ✅ **Streamlit Frontend** -- simple UI for interacting with the
  system.\
- ✅ **LangChain + OpenAI/Groq** -- natural language interface for
  querying and reasoning.\
- ✅ **Environment-based Secrets** -- secured via `.env`.

---

## 📂 Project Structure

    ├── app.py          # Main FastAPI application
    ├── sqlite.py       # SQLite helper functions for DB interaction
    ├── student.db      # SQLite database with student data
    ├── requirements.txt # Python dependencies
    └── README.md       # Project documentation

---

## ⚙️ Installation

1.  **Clone the repository**

    ```bash
    git clone https://github.com/your-username/student-db-ai.git
    cd student-db-ai
    ```

2.  **Create and activate a virtual environment**

    ```bash
    python -m venv venv
    source venv/bin/activate   # Linux/Mac
    venv\Scripts\activate      # Windows
    ```

3.  **Install dependencies**

    ```bash
    pip install -r requirements.txt
    ```

4.  **Set up environment variables**\
    Create a `.env` file in the project root with your API keys:

    ```ini
    OPENAI_API_KEY=your_openai_api_key
    GROQ_API_KEY=your_groq_api_key
    ```

---

## ▶️ Usage

### Run FastAPI Backend

```bash
uvicorn app:app --reload
```

API will be available at: <http://127.0.0.1:8000>

### Run Streamlit Frontend

```bash
streamlit run app.py
```

---

## 📡 API Endpoints

Some available endpoints (examples):

- `GET /students` → Fetch all students\
- `GET /student/{id}` → Get student details by ID\
- `POST /student` → Add a new student\
- `POST /ai-query` → Query database with natural language (via
  LangChain + OpenAI/Groq)

_(Endpoints may vary based on your implementation in `app.py`)_

---

## 🛠️ Tech Stack

- **Backend:** FastAPI, Uvicorn\
- **Frontend:** Streamlit\
- **Database:** SQLite\
- **AI/LLM:** LangChain, OpenAI, Groq\
- **Utilities:** Python Dotenv, SSE-Starlette

---

## 🔮 Future Improvements

- 🔐 Authentication & role-based access\
- 📊 Advanced analytics dashboard in Streamlit\
- ☁️ Deployment with Docker & CI/CD\
- 🤖 More LLM integrations

---

## 🤝 Contributing

Contributions are welcome!\
Please fork the repo, make your changes, and submit a PR.

---

## 📜 License

This project is licensed under the **MIT License** -- feel free to use
and modify it.
