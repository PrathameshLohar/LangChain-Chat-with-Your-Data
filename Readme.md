# LangChain Chat with Your Data

This repository demonstrates how to build **data-aware chat and question-answering systems** using **LangChain**.
It walks step-by-step through loading custom data, splitting text, creating embeddings, storing them in vector databases, retrieving relevant context, and finally enabling **conversational chat with your own data**.

---

## Architecture Overview
![](images/pipeline-architecture.jpg)

---

## Repository Structure

```
.
├── 01_document_loading.ipynb
├── 02_document_splitting.ipynb
├── 03_vectorstores_and_embeddings.ipynb
├── 04_retrieval.ipynb
├── 05_question_answering.ipynb
├── 06_chat.ipynb
├── docs
│   ├── Blendle's Employee Handbook e367aa77e225482c849111687e114a56.md
│   ├── Party and study budget 49f8b0f9dfbf45ea8ed15dd11c99e28d.md
│   └── cs229_lectures
│       ├── MachineLearning-Lecture01.pdf
│       ├── MachineLearning-Lecture02.pdf
│       └── MachineLearning-Lecture03.pdf
└── images
    ├── 1-Document_loaders.png
    ├── 2-Types_of_text_splitters.jpg
    ├── 2-Types_of_text_splitters-indetail.jpg
    ├── 3-embbeding_and_vectorstore.png
    ├── 4-LLM-aided-retrieval.png
    ├── 4-contextual-compression.png
    ├── 5-RetrivalQAChain.png
    ├── 5-three-additional-methods-for-retrieval.png
    └── 6-ConversationalRetrievalChain.png
```

---

## Project Overview

The goal of this project is to **build an end-to-end LangChain pipeline** that allows you to:

* Load data from multiple sources
* Chunk and preprocess documents effectively
* Convert text into embeddings
* Store and retrieve data using vector databases
* Apply advanced retrieval strategies
* Perform robust question answering
* Enable conversational chat with memory

Each notebook builds on the previous one.

---

## Key Components

### 1. Document Loading

Learn how to load data from various sources like **PDFs, URLs, and YouTube transcripts**.
The notebook `01_document_loading.ipynb` covers techniques for ingesting and preparing your documents.

![Document Loading](images/1-Document_loaders.png)

---

### 2. Document Splitting


The `02_document_splitting.ipynb` notebook shows different types of **text splitters** in LangChain to prepare documents for better downstream processing.

![Text Splitters](images/2-Types_of_text_splitters.jpg)

![Text Splitters In Detail](images/2-Types_of_text_splitters-indetail.jpg)

---

### 3. Vectorstores and Embeddings


Learn how to store document embeddings and query the stored information using **ChromaDB** in the `03_vectorstores_and_embeddings.ipynb`.

Covered techniques:

* Semantic similarity search
* Maximum Marginal Relevance (MMR)
* Metadata filtering

![Embeddings and Vectorstores](images/3-embbeding_and_vectorstore.png)

---

### 4. Advanced Retrieval Techniques

The `04_retrieval.ipynb` notebook introduces advanced retrieval methods to improve relevance and accuracy.

Techniques include:

* **LLM-aided retrieval**

  * **Self-Query retriever**
    
    ![LLM Aided Retrieval](images/4-LLM-aided-retrieval.png)
  * **Contextual Compression**
    
    ![Contextual Compression](images/4-contextual-compression.png)

* **SVM Retriever**
* **TF-IDF Retriever**
* Improving results using **MMR**



---

### 5. Question Answering


The `05_question_answering.ipynb` notebook focuses on multiple **QA aggregation strategies**:
    ![Retrieval QA Chain](images/5-RetrivalQAChain.png)

* **Map Reduce**
* **Refine**
* **Map Rerank**


    ![Additional QA Methods](images/5-three-additional-methods-for-retrieval.png)

---

### 6. Chat with ConversationalRetrievalChain

The `06_chat.ipynb` demonstrates how to build a **multi-turn conversational chatbot** using LangChain’s `ConversationalRetrievalChain`.

Features:

* Conversation memory
* Context-aware responses
* Retrieval-augmented generation

![Conversational Retrieval Chain](images/6-ConversationalRetrievalChain.png)

---

## Requirements

Install the required dependencies:

```bash
pip install langchain chromadb openai numpy pandas scikit-learn nltk requests
```

> Make sure you set your OpenAI API key as an environment variable.

---

## Getting Started

1. Clone the repository:

```bash
git clone https://github.com/PrathameshLohar/LangChain-Chat-with-Your-Data.git
cd LangChain-Chat-with-Your-Data
```

2. Start running notebooks sequentially:

```bash
jupyter notebook
```

Begin with `01_document_loading.ipynb` and follow the order.

---

## Use Cases

* Chat with PDFs and internal documents
* Knowledge base Q&A systems
* Internal company assistants
* Research paper assistants
* Educational chatbots

---

## Contributing

Contributions are welcome.
Feel free to fork the repository, create a feature branch, and submit a pull request.

---

## License

This project is licensed under the **MIT License**.

---

## Author

**Your Name**
GitHub: [https://github.com/PrathameshLohar](https://github.com/PrathameshLohar)

---