# CyberRAG: Cybersecurity Knowledge Assistant

CyberRAG is a lightweight Retrieval-Augmented Generation (RAG) system designed to answer cybersecurity-related questions using information retrieved from a domain-specific knowledge base.

The project was developed as an academic demonstration of how semantic search, vector databases and language models can be integrated to generate context-based responses without additional model training.

## Objectives

- Demonstrate the fundamental architecture of a RAG system.
- Retrieve relevant cybersecurity information using semantic similarity.
- Generate answers based on retrieved evidence.
- Reduce irrelevant responses through evidence filtering.
- Provide a simple interactive interface for users.

## System Architecture

```mermaid
flowchart TD
    A[Cybersecurity Dataset] --> B[Data Preprocessing]
    B --> C[Text Chunking]
    C --> D[MiniLM Embeddings]
    D --> E[FAISS Vector Index]
    Q[User Question] --> F[Query Embedding]
    F --> G[Semantic Retrieval]
    E --> G
    G --> H[Evidence Filtering]
    H --> I{Evidence available?}
    I -->|Yes| J[Context Construction]
    J --> K[FLAN-T5-Large]
    K --> L[Generated Answer]
    I -->|No| M[Insufficient Evidence]
```

## Dataset

The system uses an existing cybersecurity question-and-answer dataset containing evidence passages. The entire dataset was processed without arbitrary sampling.

| Parameter | Value |
|---|---:|
| Original records | 1,563 |
| Unique evidence documents | 1,485 |
| Generated text chunks | 1,576 |
| Chunk size | 128 tokens |
| Chunk overlap | 24 tokens |
| Embedding dimensions | 384 |

The dataset name, original source link and license should be added here before public distribution.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | System implementation |
| Pandas and NumPy | Data processing |
| PyTorch | Model inference |
| Sentence Transformers (all-MiniLM-L6-v2) | Semantic embeddings |
| FAISS (IndexFlatIP) | Exact vector similarity search |
| Hugging Face Transformers | Language model integration |
| Google FLAN-T5-Large | Answer generation |
| Gradio | Interactive user interface |
| Google Colab | Development and execution |
| Google Drive | Persistent component storage |

## How It Works

1. Evidence passages are extracted, deduplicated and divided into overlapping token-based chunks.
2. MiniLM converts each chunk into a normalized 384-dimensional vector.
3. FAISS stores the vectors and retrieves the ten most similar candidates for a user question.
4. Evidence with fewer than 20 words or a cosine similarity score below 0.40 is removed.
5. Up to five remaining chunks are selected to construct the generation context.
6. FLAN-T5-Large generates an answer using few-shot prompting and retrieved context.
7. If no evidence passes the filter, the system returns an insufficient-evidence response without invoking the generation model.

The filtering parameters are preliminary demonstration settings, not experimentally optimized thresholds.

## Installation and Usage

### Requirements

- Python 3
- Google Colab (recommended)
- Google Drive for saved components
- GPU acceleration (recommended for FLAN-T5-Large)

Install the required dependencies:

```bash
pip install pandas numpy torch faiss-cpu sentence-transformers transformers gradio
```

### Development Notebook

Open `CyberRAG.ipynb` in Google Colab, select a GPU runtime and execute the implementation cells in order. The notebook contains the data preparation, indexing, retrieval, generation, preliminary evaluation and component-saving procedures.

### Demonstration Notebook

The separate `CyberRAG_Demo.ipynb` is intended to load previously saved components and launch the interface without repeating dataset preprocessing or embedding generation.

Save the components from the development notebook to `MyDrive/CyberRAG/` before running the demonstration notebook. A fresh runtime still requires loading the models into memory.

## Project Structure

Suggested repository organization:

```text
CyberRAG/
├── README.md
├── CyberRAG.ipynb
└── CyberRAG_Demo.ipynb
```

Saved runtime components in Google Drive:

```text
MyDrive/CyberRAG/
├── chunks.pkl
├── faiss.index
├── embedding_model/
└── generation_model/
```

Large model files do not need to be committed to GitHub. Only load pickle files from trusted sources.

## User Interface

The Gradio interface is designed to accept a cybersecurity question and display:

- Generated answer
- Number of retrieved chunks
- Highest similarity score
- Average similarity score

The interface can be launched from Colab using `demo.launch(share=True)`. The generated public link is temporary and requires an active runtime. Do not submit confidential information through a public demonstration link.

## Example Questions

- What is multi-factor authentication?
- What is the purpose of a firewall?
- How can I protect myself from phishing?
- How can I create a strong password?
- How can I protect my personal information online?

## Preliminary Evaluation

The initial evaluation involved ten cybersecurity questions and two unrelated questions.

| Metric | Observed result |
|---|---:|
| Embedding generation time | 2.61 seconds |
| Embedding matrix memory | 2.31 MB |
| Baseline average retrieval time | 0.0138 seconds |
| Baseline average generation time | 1.9954 seconds |
| Baseline average response time | 2.0091 seconds |
| Preliminary threshold decision accuracy | 100% (12/12) |

These measurements were obtained during development in Google Colab. The threshold was selected using the same 12 questions, so the decision accuracy is not an independent test result and does not represent answer accuracy. Timing depends on hardware and runtime conditions.

## Limitations

- Some generated answers are incomplete or overly general.
- Semantic similarity does not guarantee evidence relevance or factual correctness.
- Some evidence passages have missing source metadata or formatting issues.
- The generation model may produce unsupported information despite grounding instructions.
- The fixed relevance threshold has not been validated on a large independent test set.
- The demonstration notebook and interface require runtime verification.

## Conclusion

CyberRAG demonstrates the integration of semantic retrieval, evidence filtering and language model generation within a simple cybersecurity knowledge assistant. It is intended for educational and academic demonstration purposes, not as a production cybersecurity advisory system.

## Author

Mohammed Abubakar

Master's in Information Technologies

Istanbul Atlas University

## License

A project license has not yet been specified. Review the dataset and model licenses before redistributing their files.
