
# Chatbot for Your Data

An AI-powered PDF chatbot built using Python, Flask, LangChain, and Retrieval-Augmented Generation (RAG).

This application allows users to upload PDF documents, explore their contents, generate summaries, and ask questions about the information contained in their documents using a Large Language Model (LLM).

The project demonstrates how Generative AI, document processing, vector databases, and semantic search can be combined to build an interactive document-question-answering application.

## Project Preview

### Application Interface
![Application Interface](screenshots/01-homepage.png)

### PDF Upload
![PDF Upload](screenshots/02-pdf-upload.png)

### Document Question Answering
![Question Answering](screenshots/question-answering.png)


## Features

- **PDF Upload:** Upload PDF documents through a simple web interface.
- **Document Processing:** Extract and split PDF content into smaller text chunks.
- **Text Embeddings:** Convert document chunks into vector representations using Hugging Face embeddings.
- **Vector Database:** Store and retrieve document embeddings using ChromaDB.
- **Semantic Search:** Retrieve relevant document content using similarity-based search.
- **AI-Powered Question Answering:** Ask questions about uploaded documents and receive context-aware answers.
- **Conversation History:** Maintain recent conversation context for follow-up questions.
- **Document Summarization:** Generate summaries of uploaded documents.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web application framework |
| LangChain | LLM and RAG integration |
| IBM watsonx.ai | Large Language Model |
| Hugging Face | Text embeddings |
| ChromaDB | Vector database |
| PyPDF | PDF document loading |
| HTML, CSS, JavaScript | Frontend development |

## How It Works

The application follows a Retrieval-Augmented Generation (RAG) workflow.

1. The user uploads a PDF document.
2. The application extracts text from the PDF.
3. The extracted text is divided into smaller chunks.
4. Hugging Face converts the text chunks into embeddings.
5. ChromaDB stores the embeddings in a vector database.
6. When the user asks a question, the application retrieves relevant document chunks.
7. The retrieved information and user's question are passed to the IBM watsonx.ai language model.
8. The model generates a response based on the retrieved document content.

## Project Structure

```text
Chatbot-for-Your-Data/
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│
├── templates/
│   └── index.html
│
├── server.py
├── server_exercise.py
├── worker.py
├── Worker_completed.py
├── worker_huggingFace.py
│
├── requirements.txt
├── Dockerfile
├── .gitignore
├── LICENSE
└── README.md
```

## Installation and Setup

**Important:** This project was developed and tested in the IBM Skills Network environment provided through Coursera.

The application uses IBM watsonx.ai with the Skills Network project configuration and environment-provided access. It is not configured as a standalone application for arbitrary local environments.

### 1. Clone the Repository

```bash
git clone https://github.com/BinayaRajThapa/Chatbot-for-Your-Data.git
```

```bash
cd Chatbot-for-Your-Data
```

### 2. Create a Virtual Environment

```bash
python -m venv my_env
```

Activate it:

**Windows:**
```bash
my_env\Scripts\activate
```

**Linux / Skills Network:**
```bash
source my_env/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Application

```bash
python server.py
```

The Flask application runs on port `8000`.

Open the application using the Skills Network environment's port preview.

**Note:** Running the application outside Skills Network may require additional IBM watsonx.ai authentication and configuration.

## Usage

1. Open the application in the browser.
2. Upload a PDF document.
3. Wait for the document processing to complete.
4. Ask questions about the uploaded document.
5. Explore the generated answers and summaries.

## Educational Purpose and Disclaimer

This project was developed as part of the **IBM AI Developer Professional Certificate** on Coursera.

It is intended strictly for educational and learning purposes, demonstrating the practical implementation of Generative AI, Large Language Models (LLMs), document processing, and Retrieval-Augmented Generation (RAG).

The application was developed and tested using the IBM Skills Network environment provided through Coursera. Its current configuration depends on the Skills Network environment and its provided IBM watsonx.ai access.

This project is not intended as a production-ready application or a commercial service. It is an educational implementation and may require additional configuration to work in other environments.

## Acknowledgements

- IBM Skills Network
- IBM watsonx.ai
- Coursera
- LangChain
- Hugging Face
- ChromaDB

---

**Developed by [Binaya Raj Thapa]**

As part of the IBM AI Developer Professional Certificate.
