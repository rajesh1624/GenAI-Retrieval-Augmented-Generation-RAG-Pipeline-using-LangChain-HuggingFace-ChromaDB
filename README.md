# GenAI | Retrieval-Augmented Generation (RAG) Pipeline using LangChain, HuggingFace & ChromaDB

## Overview
This project implements an end-to-end Retrieval-Augmented Generation (RAG) pipeline that enables context-grounded question answering over enterprise PDF documents.

The system integrates document ingestion, semantic chunking, embedding generation, vector storage, semantic retrieval, and LLM-based response generation.

---

## Objective
To build a scalable RAG architecture that ingests PDF documents, generates semantic embeddings, stores them in a vector database, retrieves relevant context based on user queries, and produces grounded responses using a Large Language Model.

---

## Architecture Flow

Document → Chunk → Embed → Store → Retrieve → Augment → Generate → Respond

---

## Step-by-Step Pipeline

### Step 1: Environment Setup  
Install LangChain, HuggingFace embeddings, ChromaDB, Groq integration, and PDF processing libraries.

### Step 2: Document Ingestion  
Load PDF documents using `PyPDFLoader` and convert them into structured LangChain `Document` objects.

### Step 3: Text Chunking  
Split large documents into manageable chunks using `RecursiveCharacterTextSplitter` to optimize retrieval precision.

### Step 4: Embedding Generation  
Generate semantic embeddings using `sentence-transformers/all-MiniLM-L6-v2`.

### Step 5: Vector Database Creation  
Store chunk embeddings in ChromaDB to enable similarity-based retrieval.

### Step 6: Retriever Configuration  
Configure retriever to perform semantic search on vectorized document chunks.

### Step 7: Query Handling  
Capture user query as retrieval anchor.

### Step 8: Context Retrieval  
Retrieve top relevant chunks from vector database.

### Step 9: Prompt Construction  
Build context-grounded prompt restricting LLM to retrieved content.

### Step 10: LLM Response Generation  
Generate final response using Groq-hosted LLaMA 3.1 model.

---

## Key Features

- Semantic chunking with overlap  
- HuggingFace MiniLM embeddings  
- Chroma vector database persistence  
- Context-grounded prompt engineering  
- Groq LLaMA integration  
- Reduced hallucination via retrieval grounding  

---

## Technologies Used

- Python  
- LangChain  
- HuggingFace Embeddings  
- ChromaDB  
- Groq (LLaMA 3.1)  
- PyPDF  

---

## Conclusion

This project demonstrates a fully functional Retrieval-Augmented Generation architecture aligned with industry best practices. By combining semantic retrieval with LLM-based generation, the system produces context-grounded, reliable responses suitable for enterprise knowledge systems and intelligent document assistants.

---

## Potential Enhancements

- Add top_k tuning and similarity threshold  
- Implement metadata filtering  
- Add evaluation metrics for retrieval quality  
- Deploy as an API using FastAPI  
