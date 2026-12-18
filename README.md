# 🏦 Bank Loan RAG System

## 📌 Project Overview

The Bank Loan RAG System is a document-based Question Answering application built using Retrieval-Augmented Generation (RAG). It helps users get information about bank loans by asking questions from uploaded loan-related PDF documents.

Instead of generating answers from general knowledge, the system retrieves relevant information from the documents and generates context-based responses using a Large Language Model (LLM).

## 🎯 Objectives

- Provide information about bank loans from PDF documents.
- Retrieve relevant content using vector search.
- Generate answers based on the retrieved context.
- Reduce incorrect or unsupported AI responses.
- Make loan-related information easier to access.

## ⚙️ Technologies Used

- Python
- Retrieval-Augmented Generation (RAG)
- LangChain
- Ollama
- ChromaDB
- Embeddings
- Large Language Models (LLM)
- PDF Document Processing

## 🔄 Project Workflow

1. Upload bank loan PDF documents.
2. Extract text from the uploaded PDFs.
3. Split the extracted text into smaller chunks.
4. Generate embeddings for the text chunks.
5. Store embeddings in ChromaDB.
6. Retrieve the top relevant chunks based on user questions.
7. Pass the retrieved context to the LLM.
8. Generate answers based on the available document content.

## ✨ Key Features

- PDF document-based question answering.
- Text extraction and document chunking.
- Embedding generation.
- ChromaDB vector storage.
- Semantic search and relevant document retrieval.
- Context-based answer generation.
- Grounded responses to reduce hallucinations.

## 📂 Project Structure

```text
Bank-Loan-RAG/
│
├── bank_loan_rag.py
├── requirements.txt
├── README.md
└── documents/
    └── bank_loan.pdf
```

*Note: Update the project structure according to your actual files.*

## 🚀 Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Folder

```bash
cd Bank-Loan-RAG
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Environment

```bash
venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Application

```bash
python bank_loan_rag.py
```

## 💡 Example Questions

- What are the eligibility criteria for a home loan?
- What documents are required to apply for a personal loan?
- What is the minimum loan amount?
- What is the loan repayment period?
- What are the interest rate details?

*Answers depend on the information available in the uploaded documents.*

## 🔮 Future Enhancements

- Support multiple bank loan documents.
- Add a user-friendly web interface.
- Integrate FastAPI for API-based access.
- Provide source citations for generated answers.
- Support different types of loans, including personal, home, and education loans.

## 👨‍💻 Author

**Muthu Raj**

B.E. Computer Science and Engineering

GitHub: [muthuraj9345](https://github.com/muthuraj9345)

---

⭐ If you find this project useful, consider giving it a star!
