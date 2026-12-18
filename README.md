# AI-Research-Intelligence-Literature-Review-Assistant
An AI-powered research assistant that uses Retrieval-Augmented Generation (RAG) to search, retrieve, analyse, and compare information across multiple academic research papers.
The system combines semantic search, vector embeddings, ChromaDB, and Google's Gemini API to provide evidence-grounded answers to research questions.

## 1. Project Overview

Academic researchers often need to review multiple research papers to understand existing methods, compare findings, identify limitations, and explore potential research directions.

Reading and comparing several papers manually takes time. Traditional keyword-based search also struggles to identify relevant information when different papers express similar concepts using different terminology.

This project addresses these challenges by building an AI-powered research intelligence system.

Users upload academic research papers in PDF format and ask questions about their contents. The system retrieves relevant passages from the uploaded documents and uses a large language model to generate answers grounded in the retrieved evidence.

The system also supports comparisons across multiple research papers.

## 2. Project Objectives

The main objectives are to:

- Build a multi-document RAG pipeline for academic research.
- Extract text and metadata from research papers.
- Divide academic documents into manageable text chunks.
- Generate semantic embeddings for document retrieval.
- Store research embeddings in a vector database.
- Retrieve relevant passages based on natural-language questions.
- Generate evidence-grounded responses using Gemini.
- Compare research approaches across multiple papers.
- Provide source filenames and page references.
- Establish a foundation for automated literature reviews and research gap analysis.

## 3. Key Features

### PDF Document Ingestion

The system accepts academic research papers in PDF format.

It extracts text from uploaded documents using PyMuPDF and retains document filenames and page numbers.

### Research Metadata Extraction

The system attempts to extract basic research metadata, including:

- Research paper title.
- Publication year.
- Abstract.
- Source filename.

Metadata extraction uses text-processing techniques and regular expressions.

Some metadata fields require manual verification because academic papers do not follow one universal formatting structure.

### Advanced Text Chunking

Large research documents are divided into smaller text segments.

Current configuration:

| Parameter | Value |
|---|---:|
| Chunk size | 700 words |
| Chunk overlap | 100 words |
| Minimum chunk length | 100 characters |

Each chunk retains its source filename, page number, and chunk identifier.

This metadata supports document traceability during retrieval.

### Semantic Search

The system uses Sentence Transformers to convert text into numerical vector representations.

Instead of relying entirely on exact keyword matches, semantic retrieval identifies passages based on similarity between the meaning of a question and the contents of the research papers.

### Vector Database

ChromaDB stores the document chunks and their embeddings.

The project uses cosine similarity to retrieve relevant research passages.

### AI-Powered Research Assistant

Google Gemini processes the retrieved passages and generates answers to research questions.

The assistant is instructed to:

- Answer using retrieved research evidence.
- Compare findings across papers.
- Identify similarities and differences.
- Avoid inventing research findings.
- Acknowledge insufficient evidence.
- Include source filenames and page references.

### Multi-Document Research Comparison

The system retrieves evidence from multiple uploaded papers and uses Gemini to compare research approaches.

Comparison dimensions include:

- Research objectives.
- Proposed methodologies.
- Retrieval strategies.
- Key contributions.
- Research limitations.
- Similarities and differences.

## 4. System Architecture

The project follows a Retrieval-Augmented Generation architecture.

```text
                ACADEMIC PDF PAPERS
                         |
                         v
                PDF DOCUMENT UPLOAD
                         |
                         v
                  TEXT EXTRACTION
                     PyMuPDF
                         |
                         v
                METADATA EXTRACTION
                         |
                         v
                  TEXT CLEANING
                         |
                         v
                  TEXT CHUNKING
                         |
                         v
               SENTENCE TRANSFORMERS
                  EMBEDDING MODEL
                         |
                         v
                    CHROMADB
                  VECTOR STORAGE
                         |
                         v
                 USER RESEARCH QUERY
                         |
                         v
                  QUERY EMBEDDING
                         |
                         v
                 SEMANTIC RETRIEVAL
                         |
                         v
                 RELEVANT TEXT CHUNKS
                         |
                         v
                    GEMINI API
                         |
                         v
                GROUNDED AI RESPONSE
                         |
                         v
                SOURCE REFERENCES
```

## 5. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab | Development environment |
| Google Gemini API | AI-powered response generation |
| Gemini 2.5 Flash | Language model |
| Sentence Transformers | Text embedding generation |
| all-MiniLM-L6-v2 | Embedding model |
| ChromaDB | Vector database |
| PyMuPDF | PDF text extraction |
| Pandas | Metadata organisation |
| NumPy | Numerical operations |
| Regular Expressions | Text cleaning and metadata extraction |

## 6. Research Papers Used

The initial knowledge base contains five academic research papers covering different approaches to Retrieval-Augmented Generation.

| Research Paper | Research Focus |
|---|---|
| Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks | Foundational RAG architecture |
| Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection | Self-reflective retrieval and generation |
| Corrective Retrieval Augmented Generation | Correcting unreliable retrieval results |
| Retrieval-Augmented Generation with Graphs (GraphRAG) | Knowledge graph-based retrieval |
| A Survey on Retrieval-Augmented Text Generation | Overview of RAG approaches |

These papers provide the research foundation for testing multi-document retrieval and comparison.

## 7. Project Implementation

The project is organised into the following implementation stages.

### Stage 1: Environment Setup

Install the required Python libraries and import the dependencies.

### Stage 2: API Configuration

Configure the Google Gemini API using a securely entered API key.

The API key is entered through a password-style input rather than hardcoded into the notebook.

### Stage 3: Document Upload

Upload academic research papers in PDF format using Google Colab's file upload functionality.

### Stage 4: PDF Text Extraction

Extract text from each research paper using PyMuPDF.

The extraction process preserves page numbers and source filenames.

### Stage 5: Metadata Extraction

Extract basic document information, including titles, publication years, and abstracts.

### Stage 6: Text Cleaning and Chunking

Clean extracted text and divide documents into overlapping chunks.

### Stage 7: Embedding Generation

Load the Sentence Transformer model:

`sentence-transformers/all-MiniLM-L6-v2`

Generate normalised vector embeddings for each text chunk.

### Stage 8: Vector Database Storage

Store document chunks, embeddings, and metadata in ChromaDB.

The collection uses cosine distance for similarity retrieval.

### Stage 9: Semantic Retrieval

Convert user questions into embeddings and retrieve relevant research passages from the vector database.

### Stage 10: AI Response Generation

Pass retrieved evidence to Gemini 2.5 Flash.

The model generates answers based on the retrieved research content.

### Stage 11: Multi-Document Comparison

Retrieve evidence from multiple research papers and generate structured comparisons.

## 8. Example Research Questions

The following questions demonstrate the intended capabilities of the research assistant.

1. What problem does traditional Retrieval-Augmented Generation attempt to solve?

2. How does Self-RAG use self-reflection to improve generated answers?

3. How does Corrective RAG respond to poor retrieval results?

4. What role do knowledge graphs play in GraphRAG?

5. What are the major limitations of Retrieval-Augmented Generation?

6. Compare traditional RAG, Self-RAG, and Corrective RAG.

7. What are the similarities and differences between the retrieval approaches discussed in the uploaded papers?

8. What research limitations appear across the uploaded documents?

## 9. Example Output Structure

The research assistant is instructed to organise its responses using the following structure:

```text
DIRECT ANSWER

A concise response to the research question.

EVIDENCE FROM THE RESEARCH PAPERS

Relevant findings retrieved from the uploaded documents.

COMPARISON OF FINDINGS

Similarities and differences across the research papers.

LIMITATIONS OF THE AVAILABLE EVIDENCE

Areas where the retrieved documents provide insufficient
information.

REFERENCES

Source filenames and corresponding page numbers.
```

## 10. Repository Structure

Suggested GitHub repository organisation:

```text
AI-Research-Intelligence-RAG/
│
├── AI_Research_Intelligence_RAG.ipynb
│
├── README.md
│
├── requirements.txt
│
├── research_papers/
│   └── README.md
│
├── screenshots/
│   └── README.md
│
├── outputs/
│   └── README.md
│
└── LICENSE
```

The `research_papers` folder is intended for the source documents. Check their licences and redistribution permissions before uploading full PDFs to GitHub.

The `screenshots` folder is intended for implementation screenshots and sample outputs.

The `outputs` folder is intended for generated literature reviews and research comparisons.

## 11. Installation and Setup

### Prerequisites

You need:

- A Google account.
- Google Colab.
- A Gemini API key.
- Academic research papers in PDF format.

### Step 1: Clone the Repository

```bash
git clone https://github.com/AYOBAMIDELE9668/AI-Research-Intelligence-RAG.git
```

### Step 2: Open the Notebook

Open `AI_Research_Intelligence_RAG.ipynb` in Google Colab.

### Step 3: Install Dependencies

```python
%pip install -q \
    google-genai \
    chromadb \
    sentence-transformers \
    pymupdf \
    pandas \
    numpy \
    ipywidgets
```

### Step 4: Configure the Gemini API

```python
from google import genai
from getpass import getpass

GEMINI_API_KEY = getpass("Enter your Gemini API key: ")

client = genai.Client(
    api_key=GEMINI_API_KEY
)

GEMINI_MODEL = "gemini-2.5-flash"
```

Never commit your API key to GitHub.

### Step 5: Upload Research Papers

Run the notebook's PDF upload cell and select the academic papers you want to analyse.

### Step 6: Execute the Notebook

Run the notebook cells sequentially to extract documents, generate embeddings, populate ChromaDB, retrieve evidence, and generate AI responses.

## 12. Current Limitations

The current implementation has several limitations.

### Metadata Extraction

Metadata extraction relies on regular expressions and document layout assumptions. It does not guarantee accurate extraction from every academic paper.

### Chunking Strategy

The current chunking approach uses word-based segmentation. It does not fully understand academic document structures such as sections, tables, equations, and references.

### Retrieval Quality

Semantic retrieval depends on the embedding model and the relevance of the stored chunks.

A relevant passage might not appear among the retrieved results.

### Citation Reliability

The system retains source filenames and page numbers. However, generated citations still require verification against the original documents.

### Research Gap Identification

The current system does not establish whether a research topic is unexplored across the entire academic literature.

It only provides a foundation for identifying possible research gaps within the uploaded documents.

### Evaluation

The current implementation does not yet include a complete quantitative evaluation of retrieval relevance, answer faithfulness, and citation accuracy.

## 13. Future Improvements

The following features are planned extensions rather than completed capabilities.

| Planned Feature | Purpose |
|---|---|
| Structure-aware chunking | Preserve academic sections and document structure |
| Hybrid retrieval | Combine semantic and keyword search |
| Reranking | Improve the relevance of retrieved passages |
| Automated literature reviews | Generate structured reviews across multiple papers |
| Research gap analysis | Identify potential gaps within the available literature |
| Citation validation | Check generated references against retrieved evidence |
| RAGAS evaluation | Evaluate retrieval and generation quality |
| Query expansion | Improve retrieval through alternative search formulations |
| Streamlit interface | Provide a user-friendly research interface |
| Research paper summarisation | Generate individual paper summaries |
| Export functionality | Export literature reviews and comparisons |

## 14. Evaluation Strategy

Future evaluation will focus on three main areas.

### Retrieval Evaluation

Measure how effectively the system retrieves relevant research passages.

Potential metrics:

- Precision@K
- Recall@K
- Mean Reciprocal Rank
- Normalised Discounted Cumulative Gain

### Generation Evaluation

Assess the quality of Gemini's responses.

Potential metrics:

- Faithfulness
- Answer relevancy
- Context precision
- Context recall

### Citation Evaluation

Assess whether generated claims are supported by the cited research passages.

This includes checking source filenames, page numbers, and whether the cited passages support the associated claims.

## 15. Skills Demonstrated

This project demonstrates practical experience in:

- Artificial Intelligence Engineering.
- Retrieval-Augmented Generation.
- Large Language Models.
- Natural Language Processing.
- Semantic Search.
- Vector Databases.
- Text Embeddings.
- Document Intelligence.
- PDF Processing.
- Prompt Engineering.
- Multi-Document Question Answering.
- Information Retrieval.
- AI Research Automation.
- Python Development.
- Google Gemini API Integration.

## 16. Project Significance

This project explores how RAG architectures support academic research workflows.

It demonstrates how unstructured academic documents can be transformed into searchable knowledge sources and connected to an LLM for evidence-grounded question answering.

The architecture also provides a foundation for more advanced research intelligence capabilities, including automated literature reviews, research comparison, and evidence-based research exploration.

## 17. Author

 Anyasi Ayobamidele Peace

Data Scientist | AI Engineer | Machine Learning Engineer

GitHub: [AYOBAMIDELE9668](https://github.com/AYOBAMIDELE9668)

## 18. Licence

This project is intended for educational, research, and portfolio demonstration purposes.

A licence should be selected before public distribution. The licences of the academic papers used as source documents remain applicable to those documents.
