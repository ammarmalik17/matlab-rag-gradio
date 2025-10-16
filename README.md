# Enhanced RAG Application

An advanced Retrieval-Augmented Generation (RAG) system that combines the power of large language models with efficient document retrieval capabilities. This application provides a complete solution for question answering over documents with enhanced features like hybrid search, query classification, and result reranking.

## Features

### 🔍 Hybrid Search
- **BM25 Keyword Search**: Traditional keyword-based search for precise term matching
- **Semantic Search**: Vector-based search using embedding models for contextual understanding
- **Ensemble Retrieval**: Combines both search methods with weighted scoring for optimal results

### 🧠 Intelligent Query Routing
- **Query Classification**: Automatically determines if a question requires document retrieval or can be answered with general knowledge
- **Performance Optimization**: Routes general knowledge queries directly to the LLM for faster responses

### 📈 Advanced Retrieval Enhancement
- **Result Reranking**: Uses cross-encoder models to improve the relevance of retrieved documents
- **Maximum Marginal Relevance (MMR)**: Ensures diverse and relevant search results

### 📁 Multi-Format Document Support
- **PDF Documents**: Process and search through PDF files
- **Text Files**: Handle plain text documents
- **Word Documents**: Support for DOCX format
- **CSV Files**: Process structured data in CSV format
- **Web URLs**: Load documents directly from URLs

### ⚡ Performance Optimizations
- **Response Caching**: Cache frequently asked questions to reduce latency
- **Batch Processing**: Efficiently process multiple documents in parallel
- **GPU Acceleration**: Automatically utilizes GPU when available for embedding generation
- **Streaming Responses**: Real-time response generation for better user experience

### 🛠️ Flexible Configuration
- **Multiple Embedding Models**: Support for Sentence Transformers, OpenAI, and Cohere embeddings
- **Persistent Storage**: ChromaDB vector database with persistent storage
- **Retry Logic**: Automatic retry mechanism for API calls
- **Configurable Parameters**: Adjustable settings for chunk size, overlap, and search parameters

## Architecture

```mermaid
graph TD
    A[User Query] --> B{Query Classification}
    B -->|General Knowledge| C[LLM Direct Response]
    B -->|Document-Specific| D[Hybrid Search]
    D --> E[BM25 Retrieval]
    D --> F[Semantic Retrieval]
    D --> G[Ensemble Results]
    G --> H[Reranking]
    H --> I[Context + Query]
    I --> J[LLM Response Generation]
    J --> K[Streaming Output]
```

## Installation

### Prerequisites
- Python 3.8 or higher
- pip package manager

### Required Packages
```bash
pip install langchain langchain-community chromadb tenacity docx2txt pypdf unstructured tiktoken gradio torch sentence-transformers
```

For OpenAI or Cohere embeddings, you'll also need:
```bash
pip install openai cohere
```

## Usage

### Basic Setup
```python
from cell5 import EnhancedRAGApplication

# Initialize the RAG application
rag = EnhancedRAGApplication(
    api_key="your-openrouter-api-key",
    embedding_model="st",  # "st" for Sentence Transformers, "openai", or "cohere"
    vector_db_path="./vector_db",
    document_storage_path="./document_storage"
)
```

### Loading Documents
```python
# Load documents from file paths
file_paths = ["document1.pdf", "document2.txt", "document3.docx"]
rag.load_documents(file_paths)

# Load documents from URLs
url_paths = ["https://example.com/document.pdf"]
rag.load_documents(url_paths)
```

### Querying
```python
# For streaming responses
for chunk in rag.generate_response_stream("What is the main topic of the documents?"):
    print(chunk, end="", flush=True)

# For direct response
context = rag.get_relevant_context("Your question here")
```

### Web Interface
```python
from cell8 import launch_gradio_interface

# Launch the Gradio web interface
launch_gradio_interface(rag)
```

The web interface will be available at `http://localhost:7860` and provides:
- Chat interface for asking questions
- File upload functionality
- System status monitoring
- Example questions for getting started

## Configuration Options

### Embedding Models
- **Sentence Transformers** (`st`): Uses `all-MiniLM-L6-v2` model (default)
- **OpenAI** (`openai`): Requires `openai_api_key` parameter
- **Cohere** (`cohere`): Requires `cohere_api_key` parameter

### Parameters
- `vector_db_path`: Path to store the ChromaDB vector database
- `document_storage_path`: Path to store downloaded documents
- `site_url`: HTTP referer for API calls
- `app_name`: Application name for API calls

## Technical Details

### Hybrid Search Implementation
The system combines two retrieval methods:
1. **BM25 Retrieval**: Uses keyword matching for precise term search
2. **Semantic Retrieval**: Uses embedding similarity for contextual understanding
3. **Ensemble Method**: Combines results with weighted scoring (50/50 by default)

### Query Classification
The lightweight classification system analyzes queries to determine if they:
- Require document-specific information (routed to retrieval)
- Can be answered with general knowledge (routed directly to LLM)

### Result Reranking
Uses a cross-encoder model (`cross-encoder/ms-marco-MiniLM-L-6-v2`) to:
- Re-rank retrieved documents based on relevance
- Improve the quality of context provided to the LLM

## Performance Considerations

### GPU Acceleration
The system automatically detects and uses GPU for:
- Embedding generation
- Cross-encoder reranking
- Other compute-intensive operations

### Caching Strategy
- Caches responses based on query and context
- Reduces API calls for repeated questions
- Improves response time for common queries

### Batch Processing
- Processes documents in batches for efficient vector storage
- Adjustable batch size based on available memory
- Parallel processing for multiple document loading

## Troubleshooting

### Common Issues
1. **Missing Dependencies**: Ensure all required packages are installed
2. **GPU Memory**: Reduce batch size if encountering memory issues
3. **API Rate Limits**: Implement proper retry logic for production use
4. **Document Processing**: Check file formats are supported

### Error Handling
- Automatic retry mechanism for API calls (3 attempts)
- Graceful degradation when optional components fail
- Detailed logging for debugging purposes

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- [LangChain](https://github.com/hwchase17/langchain) for the RAG framework
- [ChromaDB](https://github.com/chroma-core/chroma) for vector storage
- [Sentence Transformers](https://www.sbert.net/) for embedding models
- [Gradio](https://gradio.app/) for the web interface
- [Hugging Face](https://huggingface.co/) for cross-encoder models