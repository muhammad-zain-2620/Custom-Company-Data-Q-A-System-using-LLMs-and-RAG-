## LangChain RAG Application (DocChat Pro)
This repository contains a Retrieval-Augmented Generation (RAG) application built using LangChain, Streamlit, and SingleStore. 
The app allows you to upload documents (PDF, TXT, or Markdown), automatically chunk and embed them, store embeddings in SingleStore as a persistent vector database, and chat with your documents using a ChatGPT-like interface.

The project demonstrates how LangChain connects document loading, text splitting, embeddings, retrieval, and prompt templates into a reliable AI workflow. 
It also includes source citations, retrieval debugging, and a reset option for clean demos.

This is a practical, production-style example of building a real AI application—not a toy chatbot.
# Custom Data Question-Answering Application using LangChain, GPT, and RAG

## Project Overview

This project is a **Retrieval-Augmented Generation (RAG)** based application that allows users to ask questions about their own documents and receive context-based answers using a GPT model.

The application uses **LangChain** to manage the RAG workflow. It splits custom data into smaller chunks, stores them in a vector database, and retrieves relevant information whenever a user submits a question. The retrieved information is then provided to the GPT model to generate a relevant answer.

## Key Features

- **Custom Data Integration:** Work with your own documents and data.
- **Document Chunking:** Divide large documents into smaller chunks for efficient retrieval.
- **Vector Database:** Store document chunks for similarity-based searching.
- **Context-Based Answers:** Retrieve relevant information before generating responses.
- **GPT Integration:** Generate natural-language answers using a GPT model.
- **Question Answering:** Ask questions and receive answers based on stored data.

## How It Works

1. **Data Input:** Provide custom documents or data to the application.
2. **Text Chunking:** Split the data into smaller, manageable chunks.
3. **Vector Storage:** Store the chunks in a vector database.
4. **User Query:** Submit a question through the application.
5. **Information Retrieval:** Search the vector database for relevant content.
6. **Answer Generation:** Pass the retrieved context to the GPT model.
7. **Final Response:** Generate and return a context-based answer.

## Technologies Used

- Python
- LangChain
- GPT Model
- Retrieval-Augmented Generation (RAG)
- Vector Database

## Installation and Setup

### 1. Clone the Repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to the Project Directory

```bash
cd <project-folder>
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

If a `requirements.txt` file is available:

```bash
pip install -r requirements.txt
```

### 5. Configure API Credentials

Add the required GPT provider API key and other configuration values to your environment variables or `.env` file, according to your implementation.

### 6. Run the Application

Run the project's main Python file:

```bash
python main.py
```

*Note: Update the installation and execution commands according to your actual project files and framework.*

## Project Objective

The main objective of this project is to make information retrieval easier by allowing users to interact with their own data through natural-language questions. It demonstrates how LangChain, GPT, vector databases, and RAG can work together to build custom question-answering applications.

## Future Improvements

- Support additional document formats.
- Improve retrieval accuracy.
- Add a user-friendly interface.
- Support multiple document collections.
- Add conversation history for follow-up questions.

## Author

**Muhammad Zain**

BS Software Engineering Graduate

- GitHub: [https://github.com/muhammad-zain-2620/)
- LinkedIn: [https://www.linkedin.com/in/muhammad-zain-ai-machine-learning-and-deap-learning-ethusiast/)

---

⭐ If you find this project useful, feel free to explore the repository!
