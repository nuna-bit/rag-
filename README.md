# Simple Retrieval-Augmented Generation (RAG) from Scratch

A simple **Retrieval-Augmented Generation (RAG)** project built with Python, Jupyter Notebook, and Ollama.

The purpose of this project is to understand how the main components of a RAG system work together: **embeddings, vector search, retrieval, prompt augmentation, and Large Language Model generation**.

This project was developed as a learning exercise based on the Hugging Face tutorial **“Code a simple RAG from scratch” by Xuan-Son Nguyen**.

---

## What is RAG?

**Retrieval-Augmented Generation (RAG)** is a technique that combines information retrieval with a Large Language Model.

Instead of asking an LLM to answer a question using only the knowledge it learned during training, a RAG system first searches an external knowledge source for relevant information.

That information is then added to the prompt before the LLM generates its answer.

In simplified form:

```text
User Question
      ↓
Create Query Embedding
      ↓
Vector Search
      ↓
Retrieve Relevant Information
      ↓
Add Information to Prompt
      ↓
Large Language Model
      ↓
Generated Answer
```

---

## About This Project

This project implements a small RAG pipeline from scratch without using RAG frameworks such as LangChain or LlamaIndex.

The external knowledge base is a text file containing facts about cats:

```text
cat-facts.txt
```

The notebook:

```text
simple-rag.ipynb
```

contains the complete implementation.

The system:

1. Loads information from `cat-facts.txt`
2. Converts the text into vector embeddings
3. Stores the text and embeddings in memory
4. Converts the user's question into an embedding
5. Compares the question with the stored embeddings
6. Uses cosine similarity to identify the most relevant information
7. Retrieves the most relevant text
8. Adds the retrieved context to the LLM prompt
9. Generates an answer using the retrieved information

---

## Project Structure

```text
rag-/
│
├── cat-facts.txt
├── simple-rag.ipynb
└── README.md
```

### `cat-facts.txt`

Acts as the external knowledge base for the RAG system.

It contains the information that the retrieval system searches when a user asks a question.

### `simple-rag.ipynb`

Contains the complete RAG pipeline, including:

* Loading the dataset
* Generating embeddings
* Creating the vector store
* Calculating cosine similarity
* Retrieving relevant information
* Building the augmented prompt
* Sending the prompt to the LLM
* Generating the final response

### `README.md`

Documentation explaining the project and how to run it.

---

## RAG Architecture

```text
                  cat-facts.txt
                       │
                       ▼
                  Text Chunks
                       │
                       ▼
                Embedding Model
                       │
                       ▼
              Vector Embeddings
                       │
                       ▼
             ┌─────────────────┐
             │  Vector Store   │
             │ Text + Vectors  │
             └─────────────────┘
                       │
                       │
User Question ─────────┘
      │
      ▼
Query Embedding
      │
      ▼
Cosine Similarity
      │
      ▼
Most Relevant Text
      │
      ▼
Retrieved Context
      +
User Question
      │
      ▼
LLM Prompt
      │
      ▼
Large Language Model
      │
      ▼
Generated Answer
```

---

## How It Works

### 1. Load the Knowledge Base

The system reads the information stored in:

```text
cat-facts.txt
```

This file acts as the external source of knowledge for the RAG application.

---

### 2. Generate Embeddings

Each piece of text is passed through an embedding model.

An embedding converts text into a numerical vector.

For example:

```text
"Cats can run at speeds of around 30 mph"
```

becomes something conceptually similar to:

```text
[0.12, -0.43, 0.28, 0.61, ...]
```

Texts with similar meanings should have vectors that are located closer together in the embedding space.

---

### 3. Store the Embeddings

The application stores both the original text and its embedding.

Conceptually:

```text
Text
+
Embedding Vector
```

This creates a simple **in-memory vector store**.

For this educational project, a dedicated vector database such as Pinecone, Qdrant, Weaviate, or pgvector is not required.

---

### 4. Embed the User Question

When a user asks a question, the question is converted into an embedding using the same embedding model.

For example:

```text
How fast can a cat run?
```

becomes another numerical vector.

---

### 5. Vector Search

The query embedding is compared with the embeddings stored in the knowledge base.

The project uses **cosine similarity** to measure how semantically similar two vectors are.

The text with the highest similarity score is considered the most relevant to the user's question.

---

### 6. Retrieve Relevant Context

The system retrieves the most relevant information from `cat-facts.txt`.

For example, if the user asks:

```text
How fast can a cat run?
```

the retrieval system might find a fact containing information about the running speed of cats.

---

### 7. Augment the Prompt

The retrieved information is inserted into the prompt sent to the language model.

Conceptually:

```text
Use the following context to answer the question.

Context:
[Retrieved information from cat-facts.txt]

Question:
How fast can a cat run?
```

This is the **Augmented Generation** part of Retrieval-Augmented Generation.

---

### 8. Generate the Answer

The Large Language Model receives both:

```text
Retrieved Context + User Question
```

and generates a final answer based on the retrieved information.

This helps ground the response in the external knowledge base instead of relying only on the model's internal knowledge.

---

## Technologies Used

* **Python**
* **Jupyter Notebook**
* **Ollama**
* **Large Language Models**
* **Embedding Models**
* **Vector Embeddings**
* **Cosine Similarity**
* **Vector Search**
* **Retrieval-Augmented Generation (RAG)**

---

## Models

### Embedding Model

The tutorial uses:

```text
hf.co/CompendiumLabs/bge-base-en-v1.5-gguf
```

The embedding model converts both the knowledge base and user queries into numerical vector representations.

### Language Model

The generation model used in the tutorial is:

```text
hf.co/bartowski/Llama-3.2-1B-Instruct-GGUF
```

The language model receives the retrieved context and generates the final response.

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/nuna-bit/rag-.git
```

Move into the project directory:

```bash
cd rag-
```

---

### 2. Install Ollama

Download and install Ollama from:

https://ollama.com/

Make sure Ollama is running before executing the notebook.

---

### 3. Download the Embedding Model

```bash
ollama pull hf.co/CompendiumLabs/bge-base-en-v1.5-gguf
```

---

### 4. Download the Language Model

```bash
ollama pull hf.co/bartowski/Llama-3.2-1B-Instruct-GGUF
```

---

### 5. Install the Python Dependencies

```bash
pip install ollama notebook
```

---

## Running the Project

The complete RAG implementation is located in:

```text
simple-rag.ipynb
```

Start Jupyter Notebook:

```bash
jupyter notebook
```

Then open:

```text
simple-rag.ipynb
```

and run the cells in order.

Alternatively, open `simple-rag.ipynb` directly in **VS Code** using the Jupyter extension.

---

## Example

A user can ask a question such as:

```text
How fast can a cat run?
```

The RAG pipeline then performs the following steps:

```text
Question
   ↓
Query Embedding
   ↓
Compare Against Stored Embeddings
   ↓
Cosine Similarity
   ↓
Retrieve Relevant Cat Fact
   ↓
Add Fact to Prompt
   ↓
Send Prompt to LLM
   ↓
Generate Answer
```

The important difference from a normal LLM request is that the model receives **retrieved information from the external knowledge base before generating its response**.

---

## What I Learned

The main purpose of this project was to understand RAG at a lower level rather than relying immediately on frameworks that abstract away the individual components.

Through this project, I explored:

* How text is converted into vector embeddings
* How embeddings represent semantic meaning
* How user queries can also be represented as embeddings
* How cosine similarity can be used for semantic search
* How vector search identifies relevant information
* How external information can be retrieved before LLM generation
* How retrieved context is incorporated into an LLM prompt
* How retrieval can help ground LLM responses
* How indexing, retrieval, and generation form the core RAG pipeline

Building the pipeline from scratch also helped me understand what higher-level tools such as **LangChain** and **LlamaIndex** automate.

---

## RAG Pipeline Summary

The complete process can be simplified into three main stages:

### Indexing

```text
Documents
   ↓
Embeddings
   ↓
Vector Store
```

### Retrieval

```text
User Question
   ↓
Query Embedding
   ↓
Similarity Search
   ↓
Relevant Documents
```

### Generation

```text
Relevant Documents
        +
User Question
        ↓
      Prompt
        ↓
       LLM
        ↓
      Answer
```

---

## Limitations

This project is intentionally small and designed for learning.

The current implementation has several limitations:

* Uses a small text dataset
* Uses an in-memory vector store
* Does not use a production vector database
* Simple document chunking
* Basic cosine similarity retrieval
* No metadata filtering
* No reranking
* No persistent vector storage
* No retrieval evaluation
* No generation evaluation
* No user interface or API

These limitations make the implementation easier to understand while exposing the fundamental components of RAG.

---

## Future Improvements

Possible future extensions include:

* Using a dedicated vector database such as **Qdrant**, **Pinecone**, or **pgvector**
* Loading larger datasets
* Supporting PDF documents
* Experimenting with different chunk sizes
* Adding chunk overlap
* Comparing different embedding models
* Adding metadata filtering
* Implementing reranking
* Testing different `top_k` retrieval values
* Adding retrieval evaluation
* Adding LLM response evaluation
* Creating a REST API
* Building a simple web interface
* Experimenting with more advanced RAG architectures
* Adding conversation history
* Comparing RAG performance across different LLMs

---

## Why Build RAG From Scratch?

Modern frameworks can create RAG pipelines with only a few lines of code.

However, implementing a simple version manually makes it easier to understand what happens underneath those abstractions.

This project helped me understand the relationship between:

```text
Embeddings
     +
Vector Search
     +
Information Retrieval
     +
Prompt Engineering
     +
Large Language Models
     =
Retrieval-Augmented Generation
```

---

## Reference

This project was developed as a learning exercise based on:

**Xuan-Son Nguyen — “Code a simple RAG from scratch”**

Hugging Face tutorial:

https://huggingface.co/blog/ngxson/make-your-own-rag

---

## Purpose

This repository is part of my exploration of **Large Language Models, Retrieval-Augmented Generation, embeddings, and vector search**.

The goal is to build a practical understanding of how the core components behind modern RAG applications work together before moving to more advanced frameworks and production architectures.
