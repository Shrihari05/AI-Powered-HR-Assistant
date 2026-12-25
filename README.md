# AI-Powered HR Assistant – Nestlé HR Policy

A Generative AI-powered conversational assistant that answers employee queries using information retrieved from Nestlé's HR Policy document. The application uses Retrieval-Augmented Generation (RAG) with Google's Gemini API to provide document-grounded responses.

## Project Overview

The objective of this project is to build a chatbot that helps users find information from an HR policy PDF through natural-language questions.

Instead of relying only on the language model's general knowledge, the application retrieves relevant content from the policy document and uses it as context to generate responses.

## Key Features

- **PDF Document Processing:** Loads and extracts text from the HR policy PDF.
- **Text Chunking:** Splits extracted text into overlapping chunks for retrieval.
- **Semantic Search:** Generates embeddings using Google's Gemini embedding model.
- **Vector Database:** Stores and retrieves document embeddings using Chroma.
- **Context-Grounded Responses:** Uses a custom prompt to restrict answers to the retrieved HR policy context.
- **Source References:** Displays the policy page numbers associated with retrieved answers.
- **Interactive Chatbot:** Provides a conversational interface using Gradio.
- **Out-of-Scope Handling:** Returns a predefined response when the requested information is not found in the policy context.

## Technology Stack

| Category | Technologies |
|---|---|
| Language | Python |
| LLM | Google Gemini API |
| Framework | LangChain |
| Embeddings | Google Generative AI Embeddings |
| Vector Database | ChromaDB |
| Document Processing | PyPDFLoader |
| Text Splitting | RecursiveCharacterTextSplitter |
| Interface | Gradio |
| Architecture | Retrieval-Augmented Generation (RAG) |

## Architecture and Workflow

1. Load the Nestlé HR Policy PDF using PyPDFLoader.
2. Extract document text and split it into chunks using RecursiveCharacterTextSplitter.
3. Generate vector embeddings for the chunks using Gemini embeddings.
4. Store the embeddings in ChromaDB.
5. Retrieve the top three relevant chunks for a user's question.
6. Pass the retrieved context and question to the Gemini language model using a custom prompt.
7. Generate a context-grounded answer and return the source policy page numbers.
8. Display the response through the Gradio chatbot interface.

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/AI-Powered-HR-Assistant.git

cd AI-Powered-HR-Assistant
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

Windows:
```bash
venv\Scripts\activate
```

Linux/macOS:
```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Add the HR policy document

Place the permitted HR policy PDF in the project directory, or update the PDF path in the notebook to point to your local document.

### 5. Configure the Gemini API key

Obtain an API key through Google AI Studio:

https://aistudio.google.com/

The notebook requests the API key interactively using `getpass`. Never commit your API key to GitHub.

### 6. Run the notebook

```bash
jupyter notebook
```

Open `AI-Powered HR Assistant.ipynb` and execute the cells in sequence. The Gradio interface launches when the final application cell runs.

## Limitations

- The current implementation uses only the Nestlé HR Policy (2012) document.
- The chatbot does not maintain conversational memory.
- Response quality depends on document content and retrieval relevance.
- The application is a course project prototype and has not been presented as a production HR system.

## Future Enhancements

- Integrate multiple HR policy documents.
- Add conversational memory for follow-up questions.
- Implement reranking to improve retrieval relevance.
- Add document upload functionality.
- Improve source citations and response evaluation.

## Author

**Shrihari C**

Generative AI and Machine Learning Project

